To create GTFS data using the [Google transitfeed library](https://github.com/google/transitfeed), the following minimum of data must be given in the specified format:

![GTFS](https://github.com/Bachelorprojekt-2017-DB/sensor_simulation/blob/master/Model/20180227_145143.jpg)

- An Agency is required, including agency_name, agency_url and agency_timezone
- A list of stops, where each stop has a unique stop_id, a stop_name, stop_lat and stop_lon, where stop_lat and stop_lon must be [WGS 84](https://en.wikipedia.org/wiki/World_Geodetic_System) compliant and stop_lon must be between -180 and 180
- A list of routes, where each route has a unique route_id, a route_short_name, route_long_name, and a route type (see [GTFS specifications](https://developers.google.com/transit/gtfs/reference/#routestxt) for possible route types)
- A list of services (calendar), where each service has a unique service_id, a boolean value for each day of the week to determine whether the service is offered on that day, as well as a start_date and end_date in "YYYYMMDD" format
- A list of trips, where each trip has a unique trip_id, and a reference to a service_id and a route_id
- A list of stop times, where each stop time has a unique stop_sequence (unique as regards the associated trip), a reference to a trip_id and a stop_id, as well as an arrival_time and a departure_time
- Optionally a list of service exceptions (calendar dates) to specify single days showing irregular service (see [GTFS specifications](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt) for more detailed information)