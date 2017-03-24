This step walks through the creation of an OpenDXL _application_ that exposes a single DXL service to the DXL fabric. The DXL service will allow for DXL clients to query [Geolocation](http://en.wikipedia.org/wiki/Geolocation) information for IP addresses and host names.

## Create Workspace Directory

The first step is to create a directory that will be used as a workspace throughout the rest of this tutorial.

`mkdir opendxl-geoip`

Change to the newly created directory:

`cd opendxl-geoip`

## Generate Application

In this step the application will be generated via the OpenDXL Bootstrap application template (`application-template`).

The Bootstrap application requires a configuration file that defines the properties of the application that is going to be generated. The 


