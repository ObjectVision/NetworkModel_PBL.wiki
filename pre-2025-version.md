In 2025, the Planbureau voor de Leefomgeving (PBL) gave Object Vision the assignment to develop a method to not only calculate the fastest routes, but also minimise travel costs. Previously, the costs were calculated for the fastest route that was calculated at that point. The quickest route was computed using Dijkstra's algorithm on a complete routeable public transport network, including waiting at home, transfers, and waiting at stops. And adding pre- and post-transport links to the result. This worked well, since travel time is available per link. However, costs are not, as the Dutch cost model has some non-linear marginal cost components for certain operators. 

To accommodate different different pre- and post-transport options, multiple impedance matrices are calculated with different attached pre- and post-transport options. 

| - | - | - | - |
| W | PT | W | walking -> public transport -> walking |
| W | PT | W | walking -> public transport -> walking |
| - | - | - | - |