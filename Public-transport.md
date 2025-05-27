### Introduction
To simulate public transport trips, we need to combine timetables with pre- and post-transport (e.g. walking from the origin to the first public transport stop, and walking from the last stop to the destination), and facilitate waiting at stops and transfers from one stop to another. Simulating public transport differs from other transport simulations as departure time is more relevant, creating a third dimension of time on top of the 2D spatial component. As the lowest cost route choice complicates the use of a 'simple' Dijkstra algorithm, we have to split the different modalities with different marginal cost components. 

### Dutch public transport price model
In monetary terms, public transport in the Netherlands can be divided into NS and non-NS operators. The NS cost model has a fixed price for approximately the first 9 kilometres, after which it is relatively constant with distance, and then, at some point, a long-distance discount is applied. To overcome this non-linearity, we split the NS-operator into short journeys (less than 9 kilometres, which we will call _K_) and long journeys (_L_). Furthermore, for the non-NS operators, a standard fixed starting sum is applied (in 2023, this is 1.08 euros). Then, an operator, concession area, and/or line-specific distance-dependent variable cost component is added. When a traveller transfers from a non-NS operator (further called _R_, for regional) onto another R-operator, the traveller does not need to pay the fixed starting sum if the transfer happens within 35 minutes. In that case, the operator will be called _O_. Furthermore, there are some exceptions to operator lines which do not have variable costs but only a fixed price for making use of that line. These can be added using more operators. 

To sum up:

| Operator Name | Abbreviation. | Remarks|
| - | - | - |
| NS-short | K | first ~9 km of a NS trip | 
| NS-long | L | NS trip longer than ~9km |
| Non-NS | O | short transfer < 35 min between check-ins |
| Non-NS | R | long transfer >= 35 min between check-ins |
| Transfer | T | transfers between operators |

### Create OD-matrices per operator
Per operator, we'll create OD-matrices. To that end, we'll develop subsets of the routable public transport network with only the links that correspond to that operator, within the relevant time window. From those sets, an impedance matrix is created using [Dijkstra's algorithm](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-general), based on the least travel time over Time-Place-Route relations. This means that from each stop of that operator to any other stop visited by that operator, the fastest path is calculated, restricted by the overall maximum public transport travel time. However, only the network of the chosen operator can be used. This means that most of the stops cannot be reached, and transfers are not allowed. One can only travel over routes. This setup is deliberately chosen to create a limited set of travel options, which later can be combined with sets, between which a parametrised number of transfers are allowed. An additional attribute that accumulates the actual travelled distance is output in the impedance matrix. As all combinations of stops are considered in this OD-matrix, the set will be filtered to omit travel to itself, and for _R_ and _O_ when the pair lies abroad or if the start and end stops are in the same stop-cluster (e.g. a train station consists of multiple train platforms, which are independent stops in the GTFS-dataset).

After calculating this set, the costs of that journey will be calculated per OD-pair. For _R_ and _O_, this is done by matching an identifier with an identifier in the price table. The identifier consists of the mode, agency, concession area, and route. If no match is found, an identifier without the route name is attempted to match. If still no match is found, an identifier without the concession area is attempted to match. For NS journeys, the departure and arrival stations are matched to a table in which all station combinations are priced, and thus the corresponding price can be retrieved. 

### Transfers
To accommodate transfers, we allow travellers to walk in a straight line between stops contained by a parametrised distance (using [join_near_values](https://github.com/ObjectVision/GeoDMS/wiki/join_near_values-function)). In addition to walking time, we also add waiting at stops to connect with all possible connecting trips. Afterwards, we filter out all invalid transfers, i.e. transfers which take longer than would fit the corresponding connecting trip. We calculate transfers between each operator group (e.g. R to R, R to O, O to L, etc.).

### Chain generation
At this point, all building blocks needed to create a public transport journey are prepared. We can now weave all possible route options together, i.e. weave all cost operators (this method is based on the [RAPTOR algorithm](https://doi.org/10.1287/trsc.2014.0534)). There are many space-time events and many potential options to travel over this three-dimensional network, which means that computer memory becomes an issue in this exploding realm of possibilities. However, there are also many options which are not allowed and should therefore not be considered (and thus not calculated). For this reason, we developed a set of all possible combinations of the operator groups with themselves, and iteratively, we combined that result again with the operators to reach the maximum number of transfers allowed. This set is then filtered by omitting all unallowed combinations: K and L are not allowed to follow each other directly, and K may not be followed by another K, and if a chain has an O, then R should always precede it. While these rules determine the final chain, a subchain of OO should be calculated as it can be combined with R preceding it. 

As all allowed chain components are defined, we combine left-hand operators with right-hand operators with the correct transfer in between. This is done by first joining the left domain with the left-hand side of the transfer using the unique toTime_Place_rel with the corresponding unique fromTime_Place_rel in the transfer set. The [join equal values](https://github.com/ObjectVision/GeoDMS/wiki/Join_equal_values) operator uses a sparse representation of the Cartesian product of these two domains. The right-hand operator consequently joins this result. The resulting domain consists of all possible paths between all departure stops of the left-hand operator towards the arrival stops of the right-hand operator. Especially the R-O and O-O sets are vast. As we now have all possible paths, we can aggregate them based on minimising travel time or travel costs. 

Many journeys have the same travel time or costs; we therefore calculate a price-time score, which ensures that journeys that have the same price but are faster are chosen over slower journeys. Similarly, journeys with the same travel time but are cheaper are preferred over more expensive journeys.

```
PriceTimeScore := MinimiseCriterium == 'Price'
                     ? price_augm*100  * max allowed total traveltime + traveltime
                     : travel time * 10000 + price_augm * 100

Price_augm := PT_price + transfer walking time * Transfer_Walking_Time_Costs + transfer waiting time * Transfer_Waiting_Time_Costs
```

The set is condensed by first taking the unique values of the OD-pair_rel, which consists of the FromTime_Place_rel and the ToTime_Place_rel, and consequently using the [min_index](https://github.com/ObjectVision/GeoDMS/wiki/Min_index) to look up all relevant attributes, e.g., price, travel time, travel distance per modality, etc. Now that the first two operators are joined together, these steps will continue until all allowed operator combination chains are calculated. Next, all calculated chains are appended, and this set is again condensed based on the price-time score. 

### Pre and post-transport options
In the model parameters, all possible pre- and post-transport options are selected, such as first walking or cycling from the origins set to all relevant stops within a parametrised constraint, or cycling to an InterCity train station, or walking from the last stop towards the destination, or cycling from an OV-fiets station towards the destination. These time-invariant connections are calculated using Dijkstra's algorithm, constrained by a maximum travel time defined per modality and connection type, over the OpenStreetMap network, just as in the [[private transport analyses]]. All allowed pre- or post-transport OD-matrices are appended.

### Analysis per departure moment
All previous time-dependent steps were calculated within a rough time window (i.e., from the first departure moment to the last departure moment plus the maximum travel time). However, the goal of this analysis is to calculate departure at set times (e.g., 07.00h and 07.05h). Therefore, we take a subset of the condensed public transport chain result set within an allowed window; all departure times which are less than or equal to the set departure time plus the max pre-transport time plus the maximum waiting at home time. To this subset, the pre-transport is joined in the same manner as the operators were joined. To this result, the post-transport is joined. Now the set could contain multiple pre- and post-transport paths (and modes), which means more condensing based on the price-time score. 

### add direct walking/biking 

