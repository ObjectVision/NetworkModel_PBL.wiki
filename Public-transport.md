To simulate public transport trips, we need to combine timetables with pre- and post-transport (e.g. walking from the origin to the first public transport stop, and walking from the last stop to the destination), and facilitate waiting at stops and transfers from one stop to another. Simulating public transport differs from other transport simulations as departure time is more relevant, creating a third dimension of time on top of the 2D spatial component. 

- [[Create routable network from GTFS-files]]

- network based on time, place, route identifiers 
- travel over routes using Dijkstra's algorithm
- join modes
- optimise using time or costs