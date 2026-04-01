# Public transport

## Introduction

To simulate public transport trips, the model combines timetables with pre- and post-transport legs (for example, walking from the origin to the first public transport stop, and walking from the last stop to the destination), and it facilitates waiting at stops and transferring from one line or operator to another. Simulating public transport differs fundamentally from simulating car or bicycle travel, because departure time matters: there is a third dimension of time on top of the 2D spatial component. A traveller cannot board a bus that has already left, and waiting costs time.

Because of the non-linear cost structure of the Dutch public transport fare system, a single Dijkstra run over a mixed network would not yield correct prices. Instead, the model separates the network into two distinct operator sets, calculates single-operator OD matrices for each, and then chains these together while re-computing prices at every join. This structure is loosely inspired by the [RAPTOR algorithm](https://doi.org/10.1287/trsc.2014.0534), which was developed independently and whose core ideas were later recognised in the literature.

The overall flow of the model is as follows:

1. Build two operator-specific subsets of the GTFS network within the relevant time window, one for non-NS public transport (`Set_R`) and one for NS (`Set_L`), via the `Get_Windowed_Agency_Set_T` template (`PublicTransport_Prep.dms`).
2. Run the GeoDMS `impedance_matrix` operator (Dijkstra) over each subset to get single-operator OD matrices `OD_R` and `OD_L` (`MakeODs.dms`).
3. Enumerate all valid transfers between stops of different OD sets (`CreateTransfers_T.dms`, `Transfers.dms`).
4. Iteratively combine operator legs with transfers into multi-leg chains (`KetenRijger_T.dms`), applying Pareto-optimal filtering per block of origins.
5. Cache the full chain result to an FSS intermediate file (`PublicTransport_Prep/x/Write_Result`), then read it back as `PublicTransport_Prep/PT`.
6. For each departure moment, join pre-transport legs, filter PT chains to the relevant time window, join post-transport legs, add direct cycling or walking, and condense to Pareto-optimal results per OD pair (`PerVetrekMoment_T.dms`).

---

## The time-expanded graph and the NodeSet

The public transport network in this model is represented as a **time-expanded graph**. In this representation, each node corresponds to a unique combination of a time step, a stop, and a route. This construction happens inside `Get_Windowed_Agency_Set_T`.

The GTFS scheduled links each connect two consecutive stops: a vehicle departs from a stop at a given time and arrives at the next stop at a later time. Each such link thus has a departure event and an arrival event. The template doubles each filtered link into its two endpoint events and takes the unique set, which produces the `NodeSet`: the set of all distinct `(time, stop, route)` triples that occur in the selected time window and agency set.

```
NodeSet := unique(doubledLinks/c_Time_Stop_Route_rel)
```

The `F1` and `F2` attributes on each link are foreign keys into this `NodeSet`, pointing respectively to the departure node and the arrival node of that link. These two attributes are passed directly to the GeoDMS `impedance_matrix` function as the from-node and to-node of each arc. Because the nodes are ordered by time, Dijkstra naturally propagates forward in time only, ensuring that a traveller can never board a vehicle before it arrives.

The combined key used throughout the model to identify a time-stop event is `c_Time_Stop`, a `uint64` value constructed as:

```
c_Time_Stop = uint64(time_index) * uint64(#Stops) + uint64(stop_index)
```

The time index and stop index can be recovered by integer division and modulo respectively. This compact encoding allows all joins across OD results, transfer sets, and chain joiners to be done via efficient equality joins, without materialising explicit time-expanded edges between consecutive time steps.

---

## Two OD sets: OD_R and OD_L

The model creates two distinct OD matrices by running the `impedance_matrix` operator over the two filtered network subsets. Both use the same call signature but differ in their input set and in how prices are subsequently computed.

**`OD_R`** covers all regional, non-NS public transport. The `Set_R` filter selects links from agencies where `Agency_rel->IsRO` is true (i.e. not NS and not foreign carriers such as DB, NMBS, and De Lijn) and where the scheduled duration is positive. The `IsRO` flag is derived in `Classifications/Agencies`: it is true for all agencies that are not classified as NS, DB, Eurobahn, NS International, or EU Sleeper.

**`OD_L`** covers NS train services. The `Set_L` filter selects links belonging to the NS agency, plus any waiting links at NS stations (links whose mode is `Waiting` and for which a `c_NS_start_end_rel` is defined). This is necessary because the Dijkstra traversal needs to be able to wait at an intermediate NS station when a connecting NS train departs later.

Both subsets are restricted to the relevant time window. The window runs from `EersteVertrekMoment` (the earliest departure moment in `MeasureMoments`) to `LaatsteAankomstMoment`, which is computed as the latest departure moment plus `MaxOVTime` plus, optionally, `MaxWachttijdThuis` if waiting at home is not counted towards travel time.

The `impedance_matrix` call uses `Duration` as the arc impedance and `Length` as the alternative impedance (`alt_imp`), which accumulates the geographic distance travelled in kilometres along the scheduled route. The result is cut at `MaxOVTime`.

After running Dijkstra, each OD result is filtered to remove travel-to-self (`IsTravelToSameStop`) and to remove pairs whose origin and destination fall within the same stop cluster (`IsStartEndWithinSameStopCluster`). Stop clusters are computed by identifying pairs of stops within a configured distance of each other; different platforms of the same station typically form such a cluster. For `OD_R` only, pairs that lie entirely outside any Dutch concession area are also removed (`IsOD_completely_foreign`), because such foreign pairs cannot be priced.

Each result row also receives two important index attributes: `uq_c_FromTime_Stop_rel` and `uq_c_ToTime_Stop_rel`. These are references into the global unique indices `uq_c_FromTime_Stop` and `uq_c_ToTime_Stop`, which are computed in `PublicTransport_Prep` as the unique set of all departure and arrival time-stop events that appear across both `OD_L/Result` and `OD_R/Result`. These indices are the keys used for all subsequent joins in the chain generation step.

---

## Price calculation per operator type

The two OD matrices store prices differently because the underlying fare structures differ.

**For `OD_R`**, prices are looked up in a `PrijsTabel` using a hierarchical identifier that is tried in order from most specific to least specific. The lookup proceeds as follows, with each level tried only if the previous one yields no match:

1. `Mode_Agency_CG_Lijn_identifier`: mode, agency name, concession area name, and route short name combined into a single string.
2. `Mode_Agency_CG_identifier`: mode, agency name, and concession area name, dropping the route.
3. `Mode_Agency_identifier`: mode and agency name only.

If none of these exact lookups succeeds, a further fallback uses the `_augmented_rev` variants, which look up the identifier directly against the concession-area and agency columns of the price table rather than against the combined identifier column. The final `PrijsTabel_rel` is the result of `MakeDefined` across all these attempts.

Each matched price table row yields two components that are stored separately on the OD result:

- `Price_I`: the fixed boarding cost (instaptarief), converted to `Ct` (euro-cents).
- `Price_O`: the variable distance cost, computed as `PrijsTabel/VariabelePrijs * Afgelegde_afstand_OV`, where the distance is the accumulated `alt_imp` in kilometres.

The separation between `Price_I` and `Price_O` is essential for the R-to-O distinction (see below).

**For `OD_L`**, prices are looked up in the NS tariff unit matrix (`TariefEenhedenMatrix`). The from-stop and to-stop are first mapped to their associated NS stations via `Stops/NS_Stations_rel`, producing a combined `c_NS_start_end_rel` key. This key is then used to look up `TariefEenhedenMatrix/Prijs_Ct`, which contains the pre-computed price in cents for every station pair. The resulting price is stored as `Price_L`.

---

## The R and O pricing distinction within regional transport

Within regional transport, a key pricing rule applies: if a traveller transfers from one regional operator to another within `MaxOverstapTijdVoorBasistarief` (by default 35 minutes) of the first check-in, the boarding cost of the second operator is waived. The second leg is then treated as an O (continuation) leg instead of a new R (boarding) leg.

This distinction is not represented by separate OD sets. Both R and O legs are computed as part of `OD_R`. The decision about whether a subsequent regional leg is R or O is made inside the `KetenRijger_T` chain joiner, at the moment of joining two legs together. The check is:

```
RO_overstap_toegestaan := Left_rel->Laatste_RO_Uitstap_Tijd 
                          + MaxOverstapTijdBinnenPrijsReis 
                          >= Right_rel->Instaptijd_RO
```

If this is true, then the combined boarding cost is `max(left Price_I, right Price_I)` rather than the sum of both. The variable cost `Price_O` is always summed regardless of transfer time.

To make this check possible, each OD result row stores `Instaptijd_RO` (the departure time of the first stop, or null if the leg is NS) and `Laatste_RO_Uitstap_Tijd` (the arrival time of the last stop, or null if the leg is NS). These timestamps are propagated through the chain result so that subsequent joiners can check whether the time constraint is still met.

Similarly, for NS legs, `Instaptijd_NS` and `Laatste_NS_Uitstap_Tijd` are tracked to support the NS through-pricing logic described below.

---

## NS through-pricing in multi-leg chains

When a chain contains two or more NS legs with an NS-to-NS transfer in between, it may be cheaper to price the entire NS segment as a single through-journey from the first NS station to the last NS station, rather than as two separate tickets. The `KetenRijger_T` template handles this by:

1. Re-computing a combined NS price (`Price_NS`) by looking up `c_NS_start_end_rel` for the combination of `Left_rel->First_NS_Station` and `Right_rel->Last_NS_Station` in `TariefEenhedenMatrix`.
2. Checking whether an NS-to-NS transfer is permitted within the allowed time window (`NS_overstap_toegestaan`).
3. Determining whether the combined price is actually cheaper than the sum of the two individual prices (`NS_overstap_voordelig`).

If `NS_overstap_zeker` is true (meaning the left chain ends with an L leg and the right chain starts with an L leg), the combined price is always used without checking whether it is cheaper. If only `NS_overstap_toegestaan` is true, the cheaper of the combined price and the sum is chosen.

The `First_NS_Station` and `Last_NS_Station` attributes are propagated through the chain result at every step, so that they remain available for re-pricing in subsequent joining steps.

---

## Transfers

Transfers allow a traveller to move from the arrival stop of one leg to the departure stop of the next leg, potentially at a different physical location, and to wait for the connecting vehicle. Transfer generation is performed in `CreateTransfers_T`, which is instantiated four times in `Transfers.dms` for all combinations of operator pairs:

- `Transfers_R_R`: from a regional arrival to a regional departure.
- `Transfers_R_L`: from a regional arrival to an NS departure.
- `Transfers_L_L`: from an NS arrival to an NS departure.
- `Transfers_L_R`: from an NS arrival to a regional departure.

The template works on two input domains: `FromDomain` (the OD result whose arrival events form the exit side of the transfer) and `ToDomain` (the OD result whose departure events form the entry side). Before the spatial join, both domains are reduced to their unique stops:

```
Uq_From := unique_uint32(FromDomain/c_ToTime_Stop_rel)
Uq_To   := unique_uint32(ToDomain/c_FromTime_Stop_rel)
```

This reduction is important for performance: the spatial join is done only over the distinct stops that appear as arrival or departure events, not over every individual trip.

The spatial join `join_near_values_uint32` then finds all pairs of stops where the exit stop lies within `MaxTransferDist` metres (straight line, crow-fly distance) of the entry stop. For each such candidate pair, the following attributes are computed:

- `Walking_Dist`: the arc length of the straight line between the two stop geometries, in decametres.
- `Walking_Time_rel`: `Walking_Dist [m] / TransferEffectiveSpeed`, converted to time steps.
- `Transfer_Time_rel`: the difference between the departure time at the entry stop and the arrival time at the exit stop, computed as `sub_or_null(To_Time_rel, From_Time_rel)`.
- `WaitingAtStop_Time_rel`: the time spent waiting at the transfer stop after walking, computed as `sub_or_null(Transfer_Time_rel, Walking_Time_rel)`.

A transfer is valid (`IsValidTransfer`) if all four of the following conditions hold:

- `Transfer_Time_rel >= Walking_Time_rel`: there is enough time to complete the walk.
- `To_Time_rel > From_Time_rel`: the departure of the connecting vehicle is strictly after the arrival of the previous vehicle (no backward time travel).
- `Transfer_Time_rel > 0`: the transfer is not instantaneous.
- `Transfer_time <= MaxOVTime`: the transfer duration does not already exceed the maximum permitted journey time.

Each valid transfer receives a monetary cost that is added to `Price_augm` during chain generation. The cost is split into a walking component and a waiting component:

```
Walking_Time_cost := Walking_time [min] * Transfer_Walking_Time_Costs
Waiting_Time_cost := WaitingAtStop_time [min] * Transfer_Waiting_Time_Costs
Time_cost         := Walking_Time_cost + Waiting_Time_cost
```

This `Time_cost` is accumulated in the `Price_T` attribute of the chain result at every transfer step.

Each valid transfer also stores `uq_c_Exit_rel` (referencing `uq_c_ToTime_Stop`, the arrival side) and `uq_c_Reboard_rel` (referencing `uq_c_FromTime_Stop`, the departure side). These are the join keys used in `KetenRijger_T`.

---

## Chain generation

All the building blocks are now in place. The chain generation step combines left operator legs, transfers, and right operator legs to produce multi-leg journeys. This is implemented in `KetenRijger_T`. The chain combinations to be calculated are defined algorithmically in `Classifications/Ketens`.

### Defining which chain combinations to compute

`Classifications/Ketens` starts from a `TariefGroep` of two base operators: R and L. It then iteratively extends this by combining each existing chain with each base operator, using the `Keten_T` template, up to `max_overstappen` times. This produces all strings of length one up to `max_overstappen + 1` over the alphabet {R, L}, for example: R, L, RR, RL, LR, LL, RRR, RRL, and so on. Each such string is one possible combination of single-operator legs. The `left` and `right` substrings, computed by splitting the name at `keten_breakpoint_pos`, define which previously computed result forms the left side and which new OD set forms the right side. The `transfer_name` is derived from the last character of the left string and the first character of the right string.

The `ToBeCalculated` and `Toegestaan` units are currently set to the full `Keten` set, meaning all combinations up to the configured maximum number of transfers are both computed and included in the final result.

### Block-based parallelisation

To manage memory, the full set of stops is randomly permuted (using `rnd_permutation`) and divided into `NumberOfStopBlocks` chunks of size `MaxStopBlockSize`. This produces the `BlockDomain`. For each block, a separate instance of `KetenGeneratie_PerBlock_T` is created via `for_each_ne`, which limits the left-side OD rows to only those trips whose origin stop falls in the current block:

```
L/Result := select_with_attr_by_cond(OD_L/Result,
    BlockSelections/rnd_rel[OD_L/Result/From_Stop_rel]
    / MaxStopBlockSize == BlockDomain_id)
```

The same block selection applies to `R/Result`. This means each block processes an independent subset of origin stops and produces an independent result, which bounds peak memory usage.

Within each block, all `ToBeCalculated` chains are instantiated via a second `for_each_ne` loop over `impl/ToBeCalculated_Ketens/name`, each invoking `KetenRijger_T` with the appropriate left, right, and transfer units.

After all chains have been computed, the results for all `Toegestane_Ketens` (the allowed chain types) are unioned into `ToegestaneKetens`, which undergoes a final Pareto-optimal selection before the block result is written. The OD key used at this block-level condensation is `combine_data(StarEvent2Stop, uq_c_FromTime_Stop_rel, To_Stop_rel)`, which represents a unique combination of origin departure event and destination stop. This means the model keeps at most one Pareto-optimal set of options per (departure time, origin stop, destination stop) combination, before collapsing across departure times in the per-departure-moment step.

All block results are then unioned into `x/Write_Result` and written to an FSS file whose name encodes the time window, analysis date, Pareto criteria, maximum number of transfers, and maximum OV time. The `PT` unit reads back from this file in read-only mode. This decoupling between writing and reading is necessary to avoid circular dependencies in the GeoDMS calculation graph.

### Joining left, transfer, and right in KetenRijger_T

The join inside `KetenRijger_T` operates in two stages using `join_equal_values_uint64`:

1. **`Join_Left_Transf`**: join `Left/uq_c_ToTime_Stop_rel` (the unique arrival event of each left-side trip) with `Transfers/uq_c_Exit_rel` (the exit side of each transfer). This finds all left-side trips that arrive at a stop from which a transfer is possible.
2. **`Join_LeftT_Right`**: join the resulting `uq_c_Reboard_rel` (the reboard event of each transfer) with `Right/uq_c_FromTime_Stop_rel` (the departure event of each right-side trip). This finds all right-side trips that depart from the transfer destination at the right time.

The result is a set of all possible paths from origin stops of the left set to destination stops of the right set, mediated by a single transfer. Because `join_equal_values` produces a sparse representation of the Cartesian product (only matching key pairs are materialised), this is efficient.

### Level-crossing penalty

After computing total travel time as the sum of left travel time, transfer time, and right travel time, an optional penalty is added for transfers involving non-at-grade modes. The flag `NeedsTranferTimePenalty` is true unless both the departing mode and the boarding mode are at-grade (gelijkvloers), meaning bus, tram, or walking. Any other combination, including transfers involving metro, rail, or ferry in either direction, triggers the `OngelijkvloersPenalty`. This models the additional time needed to navigate stairs, escalators, or lifts at stations.

### Validity check and Pareto filtering within KetenRijger_T

Two basic validity checks are applied to every path in `Join_LeftT_Right`:

- `IsTravelToSameStop`: the origin stop of the left leg must differ from the destination stop of the right leg.
- `IsJourneyLongerThanAllowed`: the total travel time must not exceed `MaxOVTime`.

Only paths satisfying both conditions pass to the Pareto filtering step.

Pareto filtering in `KetenRijger_T` uses the attributes defined in `Classifications/KetenRijgerParetoAttr`: `Price_augm`, `resttijd_zonder_RO_overstap`, and `resttijd_zonder_NS_overstap`. The latter two are rest-time attributes that track how much time remains in the allowed journey time window after the latest potential R-to-R or NS-to-NS transfer deadline. Including these ensures that the chain joiner retains options that are sub-optimal in price or time but that allow favourable pricing combinations in a subsequent joining step.

The Pareto filter proceeds in two stages, applied to the set `Valid1` of paths that pass the validity checks. First, a pre-selection picks one good candidate per OD pair using `min_index` on the first Pareto attribute, then retains all options that are better than this candidate on at least one Pareto attribute (`pe_compared_to_good_candidate`). This pre-selection step reduces the set to a manageable size. Second, a self-join (`pareto_vergelijker`) over the remaining candidates identifies dominated options: path A dominates path B if A is less-than-or-equal on all Pareto attributes and strictly less on at least one (ties are broken by index). Dominated paths are removed.

---

## Pre- and post-transport connections

Pre-transport (voortransport) and post-transport (natransport) connections represent the legs at the beginning and end of a journey that are not on public transport: walking or cycling from an origin to a public transport stop, and walking or cycling from a stop to a destination. These are computed once as time-invariant OD matrices over the OpenStreetMap pedestrian or cycling network, using Dijkstra as in the private transport analyses.

The set of connection types to compute is defined in `Classifications/TimeInvariantTypes`, which is the Cartesian product of `TimeInvariant_ConnectionTypes` and `TimeInvariant_Modes`. The connection types define which origin and destination sets are used:

- `Org` to `Stops`: walking or cycling from origins to all stops.
- `Stops` to `Dest`: walking or cycling from all stops to destinations.
- `Org` to `RMT_Stops`: walking or cycling to rail, metro, or tram stops specifically.
- `Org` to `RM_Stops`: walking or cycling to rail or metro stops.
- `OVF_Stops` to `Dest`: cycling from OV-fiets stations to destinations.
- `RMT_Stops` to `Dest`: walking or cycling from rail, metro, or tram stops to destinations.
- `Org` to `Ric_Stops`: cycling to intercity station stops.

For each combination, `Create_TimeInvariantConnection_T` in `PublicTransport_Prep.dms` calls `CreateNetwork_Pedestrian_Bike_T` using the appropriate OSM network (walking or cycling). Three optimised networks are pre-computed and reused: `Create_Optimised_Network_Walking`, `Create_Optimised_Network_Cycling`, and `Create_Optimised_Network_EBike`.

The maximum travel time per connection type and mode is controlled by `ModelParameters/Max{Mode}Time_{ConnectionType}`, for example `MaxWalkingTime_Org2Stops` and `MaxCyclingTime_Stops2Dest`.

---

## Per-departure-moment analysis

All previous steps produce a time-windowed result covering the full range of departure moments. The goal of the analysis is to compute results for specific departure times defined in `ModelParameters/Advanced/MeasureMoments`. For each such moment, `PerVetrekMoment_T` is instantiated via `for_each_ne` in `PublicTransport.dms`.

### Step 1: select PT chains within the voortransport window

The cached `PublicTransport_Prep/PT` is filtered to `Within_VW_Window`, containing only chains whose PT departure time satisfies:

```
PT/From_Time_rel <= inTime + Max_V_Time + MaxWachttijdThuis
```

where `Max_V_Time` is the maximum pre-transport time across all configured voortransport types. This is the latest possible public transport departure that a traveller leaving at `inTime` could still board, given the maximum walking or cycling time and the maximum time they are allowed to wait at the first stop.

### Step 2: join pre-transport to PT chains (Add_V_to_PT)

The pre-transport unit `V` (a union of all voortransport OD matrices) is joined with `Within_VW_Window` via `join_equal_values_uint64` on `V/To_Place_rel` and `Within_VW_Window/From_Place_rel`. Every combination of a pre-transport leg arriving at a stop and a PT chain departing from that same stop is considered.

For each such combination, the following validity conditions are checked:

- `IsWachttijdValid`: the traveller arrives at the stop before the PT vehicle departs (the waiting time is non-negative).
- `Wachttijd_Time_rel <= MaxWachttijdThuis`: the waiting time at the first stop does not exceed the configured maximum.
- `IsVTimeNotTooLong`: the pre-transport travel time is within the maximum for its mode (`MaxWalkingTime_Org2Stops` or `MaxCyclingTime_Org2Stops`).
- `IsPT_departureEvent_ActualPT`: the PT departure event is a genuine scheduled link departure, not a waiting or transfer link. This is verified by looking up `PT_c_fromTime_Stop_rel` in `ScheduledLinks/c_fromTime_Stop_rel`. This check guards against combining pre-transport with an intermediate waiting arc in the PT chain.

If the pre-transport mode is cycling, an additional `FietsVoortransport_Penalty` is added to the cycling time. Total travel time is computed as the sum of `W_time` (waiting time at home, included only if `WachttijdThuisMeetellen` is true), `V_time` (pre-transport time), and `PT_time` (PT travel time). The `c_fromTime_Place_rel` of the resulting combined leg is assigned from the pre-transport origin at departure time `inTime + Wachttijd_Time_rel`.

### Step 3: join post-transport to V+PT chains (Add_N_to_VPT)

The post-transport unit `N` is joined with `Add_V_to_PT/Result` on `Add_V_to_PT/Result/To_Place_rel` and `N/From_Place_rel`. Validity: total journey time (V + PT + N) must not exceed `MaxTravelTime`, and the post-transport leg must be within `MaxWalkingTime_Stops2Dest` or `MaxCyclingTime_Stops2Dest` for its mode.

### Step 4: add direct cycling or walking

The `Direct_OD` unit (direct cycling or walking OD matrix, computed in `PublicTransport_Prep`) is unioned with `Add_N_to_VPT/Result` to form `Union_with_DirectOD`. For direct journeys, the departure time is `inTime`, the arrival time is `inTime + Duration_seconds`, `PT_time` and `N_time` are zero, and `V_time` equals the full journey duration. This allows direct travel to compete with public transport options on equal footing.

### Step 5: first condensation over (departure time-place, destination)

`Union_with_DirectOD` may contain multiple paths for the same traveller departing at the same time from the same origin towards the same destination, via different routes or with different departure moments from the first stop. The first condensation step partitions the set by `(uq_c_FromTime_Place_rel, To_Place_rel)`, which identifies a unique combination of origin departure event and destination place. Within each partition, Pareto-optimal filtering is applied using `FinalParetoAttr`. The result is `Result_AfterFirstCondensation`. This set may still contain multiple rows per origin-destination pair, because the same origin and destination could be served by different departure times.

### Step 6: second condensation over (origin, destination)

A second Pareto-optimal filter is applied over `(From_Place_rel, To_Place_rel)`, collapsing across all departure times. This produces `Result_AfterSecondCondensation`, the final result set with at most one Pareto-optimal row per origin-destination pair.

### Step 7: export

The final result is exported from `CreateExports` as a semicolon-delimited CSV file per block of origins. The file includes origin name, destination name, total travel time in minutes, price, augmented price, modes used, distances per mode, and the separate time components (waiting at home, pre-transport, PT, post-transport). Which combination of columns is exported is controlled by `ModelParameters/Export_AfgelegdeAfstand` and `ModelParameters/Export_Prijsinformatie`.

---

## Direct walking and cycling

When no public transport option is viable, or when walking or cycling directly is faster, a direct connection provides a fallback and a competitor. `PublicTransport_Prep/Direct_OD` references the result of the private transport walking or cycling OD matrix, depending on `AllowDirectCyclingOverWalking`. The price is zero unless `IncludeCyclingCostsInPrice` or `IncludeWalkingCostsInPrice` is set, in which case the augmented price is `Impedance [min] * Direct_Cycling_Time_Costs` or the walking equivalent. Direct connections have `PT_time`, `N_time`, and `W_time` equal to zero; their full duration is recorded as `V_time`. They compete with PT-based connections in both condensation steps.
