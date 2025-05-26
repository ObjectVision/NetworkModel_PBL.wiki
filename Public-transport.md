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
Per operator, we'll create OD-matrices. To that end, we'll create subsets of the routable public transport network with only the links that correspond to that operator, within the relevant time window. From those sets, an impedance matrix is created using [Dijkstra's algorithm](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-general), based on the least travel time over Time-Place-Route relations. This means that from each stop of that operator to any other stop visited by that operator, the fastest path is calculated, restricted by the overall maximum public transport travel time. However, only the network of the chosen operator can be used. This means that most of the stops cannot be reached, and transfers are not allowed. One can only travel over routes. This setup is deliberately chosen to create a limited set of travel options, which later can be combined with sets, between which a parametrised number of transfers are allowed. An additional attribute that accumulates the actual travelled distance is output in the impedance matrix. As all combinations of stops are considered in this OD-matrix, the set will be filtered to omit travel to itself, and for _R_ and _O_ when the pair lies abroad or if the start and end stops are in the same stop-cluster (e.g. a train station consists of multiple train platforms, which are independent stops in the GTFS-dataset).

After calculating this set, the costs of that journey will be calculated per OD-pair. For _R_ and _O_, this is done by matching an identifier with an identifier in the price table. The identifier consists of the mode, agency, concession area, and route. If no match is found, an identifier without the route name is attempted to match. If still no match is found, an identifier without the concession area is attempted to match. For NS journeys, the departure and arrival stations are matched to a table in which all station combinations are priced, and thus the corresponding price can be retrieved. 

### Transfers
To accommodate transfers, we allow travellers to walk in a straight line between stops contained by a parametrised distance (using [join_near_values](https://github.com/ObjectVision/GeoDMS/wiki/join_near_values-function)). In addition to walking time, we also add waiting at stops to connect with all possible connecting trips. Afterwards, we filter out all invalid transfers, i.e. transfers which take longer than would fit the corresponding connecting trip. We calculate transfers between each operator group (e.g. R to R, R to O, O to L, etc.).

### Chain generation
To allow 


### Grammatica:
zonder-OV-keten ::= voortransport
voortransport ::= w | c 
natransport ::= w | c
NS-keten ::= k
NS-keten ::= l+
R-keten ::= (r | o)+ 
P1 ::= R-keten  (NS-keten R-keten)*
P2 ::= R-keten (NS-keten R-keten)* NS-keten
P3 ::= NS-keten (R-keten NS-keten)*
P4 ::= NS-keten (R-keten NS-keten)* R-keten
OV-keten ::= P1 | P2 | P3 | P4



First, we have to [[create routable network from GTFS-files|create a routable network from the GTFS-files]]. 
- network based on time, place, and route identifiers 
- Travel over routes using Dijkstra's algorithm
- join modes
- optimise using time or costs