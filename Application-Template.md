# Overview

The "Application" template generates an OpenDXL "application". An application runs persistently and can
listen for DXL events and/or register DXL services.

# Configuration

## Example

````python
###############################################################################
## Application
###############################################################################

[Application]
# The name of the application (will be used for the Python package name)
name=myapp
# The full name of the application
fullName=My DXL Application
# The name of the application class (Python class name)
appClassName=MyDxlApplication
# Copyright information for the application (optional)
copyright=Copyright 2017
# A comma delimited list of event handler names. For each handler specified, a
# corresponding section must be defined within this configuration file
# (See "Event Handlers" below). This section is optional (an application
# is not required to register DXL event handlers).
eventHandlers=eventhandler1
# A comma delimited list of service names. For each service specified, a
# corresponding section must be defined within this configuration file
# (See "Services" below). This section is optional (an application
# is not required to expose DXL services).
services=service1
# A comma delimited list of Python packages the application requires.
# These packages will be added to the appropriate files (setup.py, etc.)
# (optional)
;installRequires=

###############################################################################
## Event Handlers
###############################################################################

[eventhandler1]
# The DXL topic associated with the event handler
topic=/some/dxl/topic
# The name for the event handler callback class (Python class name)
className=Event1Callback
# Whether the event handler should be invoked on a thread other than the
# incoming message thread. A separate thread must be used if synchronous
# DXL requests are made in the callback (which could cause deadlock).
# (optional, defaults to "yes")
;separateThread=yes

###############################################################################
## Services
###############################################################################

[service1]
# The "type" to associate with the service (a string used to uniquely identify
# the service type). Allows for multiple instances of the same service to be
# identified via their "type".
serviceType=/mycompany/service/myservice
# A comma delimited list of request handler names for the service. For each
# handler specified, a corresponding section must be defined within this
# configuration file. This section is optional (a service is not required to
# have request handlers).
requestHandlers=service1requesthandler1

[service1requesthandler1]
# The DXL topic associated with the request handler
topic=/mycompany/service/myservice/request1
# The name for the request handler callback class (Python class name)
className=Service1Request1Callback
# Whether the request handler should be invoked on a thread other than the
# incoming message thread. A separate thread must be used if synchronous
# DXL requests are made in the callback (which could cause deadlock).
# (optional, defaults to "yes")
separateThread=yes

```


## Application Section

| Name | Required | Description |
| -----|----------| ------------|
| name | yes | The name of the application (will be used for the Python package name) |
| fullName | yes | The full name of the application |
| appClassName | yes | The name of the application class (Python class name) |
| copyright | no | Copyright information for the application |
| eventHandlers | no | A comma delimited list of event handler names. For each handler specified, a corresponding section must be defined within this configuration file (See ["Event Handler" section](#event-handler-section) below). |
| services | no | A comma delimited list of service names. For each service specified, a corresponding section must be defined within this configuration file (See ["Service" section](#service-section) below). |
| installRequires | no | A comma delimited list of Python packages the application requires. These packages will be added to the appropriate files (setup.py, etc.) |

## Event Handler Section

| Name | Required | Description |
| -----|----------| ------------|
| topic | yes | The DXL topic associated with the event handler |
| className | yes | The name for the event handler callback class (Python class name) |
| separateThread | no | Whether the event handler should be invoked on a thread other than the incoming message thread. A separate thread must be used if synchronous DXL requests are made in the callback (which could cause deadlock). (defaults to "yes") |

## Service Section

| Name | Required | Description |
| -----|----------| ------------|
| serviceType | yes | The "type" to associate with the service (a string used to uniquely identify the service type). Allows for multiple instances of the same service to be identified via their "type". |
| requestHandlers | no | A comma delimited list of request handler names for the service. For each handler specified, a corresponding section must be defined within this configuration file (See ["Request Handler" section](#request-handler-section) below). |

## Request Handler Section

| Name | Required | Description |
| -----|----------| ------------|
| topic | yes | The DXL topic associated with the request handler |
| className | yes | The name for the request handler callback class (Python class name) |
| separateThread | no | Whether the request handler should be invoked on a thread other than the incoming message thread. A separate thread must be used if synchronous DXL requests are made in the callback (which could cause deadlock). (defaults to "yes") |
