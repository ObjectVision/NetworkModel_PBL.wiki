Private transport refers to all forms of transportation by car, bike, or on foot. For cycling and walking, the OpenStreetMap (OSM) network is used; for car travel, either the OSM or the TomTom network can be used and is parametrised. 

### Preparing OSM
The OpenStreetMap data is downloaded per area as a shapefile. In addition to using the Dutch network (split into provinces), the German neighbouring regions to the east are downloaded and included (i.e., Bundesland Niedersachsen, Regierungsbezirk Düsseldorf, Regierungsbezirk Köln, Regierungsbezirk Münster), and Belgium is included to the south. All areas are combined, and relevant attributes are collected, e.g., road type, speed limit, and whether a road is one-directional. 

The attribute of speed limit is not always included, and it is not always plausible. However, it is essential to be included and plausible. Hence, we try to correct it. If the speed is defined and larger than zero and below 140 km/hr, it is deemed plausible. However, if not, we use the 90th percentile per road type (if not defined, we use a parameterised low speed, e.g., 30 km/hr). Furthermore, some additional checks are included. If the resulting max speed is below 80 km/hr, and it is a motorway, the 90th percentile is also used. If the resulting speed is still 0 km/h, the parametrised default car speed is used (e.g., 50 km/h), and if the speed is still below 15 km/h, we set the maximum speed to 15 km/h. 

The TomTom congestion data can be accessed via the TomTom network (described later on this page) or added to the OpenStreetMap (OSM) network. However, the TomTom segments do not directly link to the OSM segments and should, therefore, be linked. Linking both networks will be done [geographically](https://github.com/ObjectVision/GeoDMS/wiki/Connect_info) with a parameterised search distance. However, to prevent linking a TomTom motorway with a closer parallel road in the OSM network, we first divided the network into motorways, majorways (primary, primary link, secondary, and secondary link), and streets (not being a motorway or majorway). 
 
### Preparing TomTom
The raw TomTom data consists of roads, junctions, historical speed networks, and historical speed profiles. 
per parameterised time (morning, noon, late evening), per moment (weekday, weekend, week, free, individual days)


### [[Network optimisation]]

### Dijkstra

### Decay
