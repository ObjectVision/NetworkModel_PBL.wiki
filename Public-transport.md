### Introduction
To simulate public transport trips, we need to combine timetables with pre- and post-transport (e.g. walking from the origin to the first public transport stop, and walking from the last stop to the destination), and facilitate waiting at stops and transfers from one stop to another. Simulating public transport differs from other transport simulations as departure time is more relevant, creating a third dimension of time on top of the 2D spatial component. As the lowest cost route choice complicates the use of a 'simple' Dijkstra algorithm, we have to split the different modalities with different marginal cost components. 

### Dutch public transport price model
In monetary terms, public transport in the Netherlands can be divided into NS and non-NS operators. The NS cost model has a fixed price for approximately the first 9 kilometres, after which it is relatively constant with distance, and then, at some point, a long-distance discount is applied. To overcome this non-linearity, we split the NS-operator into short journeys (less than 9 kilometres, which we will call _K_) and long journeys (_L_). Furthermore, for the non-NS operators, a standard fixed starting sum is applied (in 2023, this is 1.08 euros). Then, an operator, concession area, and/or line-specific distance-dependent variable cost component is added. When a traveller transfers from a non-NS operator (further called R, for regional) onto another R-operator, the traveller does not need to pay the fixed starting sum if the transfer happens within 35 minutes. In that case, the operator will be called _O_. 

To  sum up:

| Name | Abbreviation. | Remarks|
| - | - | - |
| NS-short | K | first ~9 km of a NS trip | 
| NS-long | L | NS trip longer than ~9km |
| Non-NS | O | short transfer < 35 min between check-ins |
| Non-NS | R | long transfer >= 35 min between check-ins |
| Transfer | T | |





First, we have to [[create routable network from GTFS-files|create a routable network from the GTFS-files]]. 
- network based on time, place, and route identifiers 
- Travel over routes using Dijkstra's algorithm
- join modes
- optimise using time or costs