[[Back to Public transport simulation|Public transport]]

# Reading GTFS text files
- Agency: Transit agencies with service represented in this dataset.
- Calendar: Service dates specified using a weekly schedule with start and end dates.
- Calendar dates: Exceptions for the services defined in the calendar.txt.
- Routes: Transit routes. A route is a group of trips that are displayed to riders as a single service.
- Shapes: Rules for mapping vehicle travel paths, sometimes referred to as route alignments.
- Stop times: Times that a vehicle arrives at and departs from stops for each trip.
- Stops: Stops where vehicles pick up or drop off riders. Also defines stations and station entrances.
- Trips: Trips for each route. A trip is a sequence of two or more stops that occur during a specific time period.

# Subset
The GTFS files contain a lot of information, but not everything is relevant for the current analysis. For example, you have to choose an analysis date. We use that date, plus the following day, for the analysis. We create from the original stops sets the protoStops wherein the WGS84 coordinates are converted into Dutch Rijksdriehoek coordinates. Moreover, we create an attribute which, based on the dates, determines where the stop is used in that time window. 