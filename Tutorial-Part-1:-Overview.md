This tutorial walks through the steps necessary to create an OpenDXL _application_ that exposes a DXL service to the DXL fabric utilizing OpenDXL Bootstrap. After the _application_ has been created, OpenDXL Bootstrap is used to create a _client wrapper_ to simplify accessing the DXL service via Python.

The DXL service created in this tutorial allows for DXL clients to query [Geolocation](http://en.wikipedia.org/wiki/Geolocation) information for IP addresses and host names. The service determines the Geolocation information by delegating incoming requests to an external RESTful web service (the DXL service wraps the web service).

[Continue to next step, Installation](Tutorial-Part-2%3A-Installation)

> The source code for the Web Service used in this tutorial can be found in the [FreeGeoIp](https://github.com/fiorix/freegeoip) GitHub repsitory.
