Each weather station is built from on a [Arduino](http://arduino.cc/) circuit. It has sensors for wind direction and speed. Each weather station has a unique hardware identifier (IMEI). 

The station is powed by a car battery which is recharged via a solar panel. 

For a weather station to be appear it must first be [created in the app](http://www.blast.nu/stations/new) and the IMEI number must be entered as the Hardware ID (hw_id). 

The weather station will then attempt to get its own ID number (the database GUID assigned by Rails). It does the by issuing a GET request to `/stations/find/:hw_id`

Once the station knows its own ID, it sends observation data via a POST request to `/measures`

