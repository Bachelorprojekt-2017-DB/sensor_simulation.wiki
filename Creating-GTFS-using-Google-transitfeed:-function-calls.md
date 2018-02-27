# Prerequisites

- This walk-through describes the **bare minimum** necessary to create a valid GTFS schedule with the Google transitfeed library. All those objects are required (except for Service, more in that chapter), there is a lot more optional data fields in the [specification](https://developers.google.com/transit/gtfs/reference/). 
- Install transitfeed lib with ``pip install transitfeed`` - does not work with python3
- Import with ``import transitfeed``
- Create a schedule (database): ``schedule = transitfeed.Schedule()``

# Create Agency

Create new Agency: ``schedule.AddAgency("agency_name", "agency_url", "agency_timezone")``

# Create Stop

- stop_lat, stop_long can be float or str and must comply with [WGS 84](https://en.wikipedia.org/wiki/World_Geodetic_System), lng must be in range [-180, 180]
- leave stop_id=None for automatic unique id allocation
- Create new Stop: ``schedule.AddStop(stop_lat, stop_long, "stop_name", stop_id=None)``

# Create Service

- When no objects created, get default service with ``service_period = schedule.GetDefaultServicePeriod()``. It will create a new ServicePeriod object and set it as default, since no ServicePeriod objects exist at the moment.
- If there are existing ServicePeriod objects, create an empty ServicePeriod object with ``service_period = transitfeed.ServicePeriod()``. This object has to be added to the schedule after customization with ``schedule.AddServicePeriodObject(service_period)
- Set start_date and end_date as a string with the format "YYYYMMDD": ``service_period.SetStartDate("start_date")`` and ``service_period.SetEndDate("end_date")``
- Set individual day's service, where dow is int from 0 for Monday to 6 for Sunday: ``service_period.SetDayOfWeekHasService(dow, has_service=True)``
- Set whole weekdays at once: ``service_period.SetWeekdayService(has_service=True)``
- Set whole weekend at once: ``service_period.SetWeekendService(has_service=True)``
- If you want to add exceptions to regular service (or build a complete irregular schedule, meaning no "Service" is created at all), see [this](https://developers.google.com/transit/gtfs/reference/#calendar_datestxt)

# Create Route

- route types can be found [here](https://developers.google.com/transit/gtfs/reference/#routestxt)
- leave stop_id=None for automatic unique id allocation
- Create new Route: ``schedule.AddRoute("route_short_name", "route_long_name", "route_type", route_id=None)``