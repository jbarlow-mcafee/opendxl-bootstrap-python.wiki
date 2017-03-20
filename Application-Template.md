# Overview

The "Application" template generates an OpenDXL "application". An application runs persistently and can
listen for DXL events and/or register DXL services.

# Configuration

## Example

...

## Application Section

| Name | Required | Description |
| -----|----------| ------------|
| name | yes | The name of the application (will be used for the Python package name) |
| fullName | yes | The full name of the application |
| appClassName | yes | The name of the application class (Python class name) |
| copyright | no | Copyright information for the application |
| eventHandlers | no | A comma delimited list of event handler names. For each handler specified, a corresponding section must be defined within this configuration file (See "Event Handlers" section below). |
| services | no | A comma delimited list of service names. For each service specified, a corresponding section must be defined within this configuration file (See "Services" below). |
| installRequires | no | A comma delimited list of Python packages the application requires. These packages will be added to the appropriate files (setup.py, etc.) |

[sdf sdf](Application-Template#event-handler-section)

## Event Handler Section

| Name | Required | Description |
| -----|----------| ------------|
| name | yes | The name of the application (will be used for the Python package name) |
| fullName | yes | The full name of the application |
| appClassName | yes | The name of the application class (Python class name) |
| copyright | no | Copyright information for the application |
| eventHandlers | no | A comma delimited list of event handler names. For each handler specified, a corresponding section must be defined within this configuration file (See [#event-handler-section]("Event Handlers") section below). |
| services | no | A comma delimited list of service names. For each service specified, a corresponding section must be defined within this configuration file (See "Services" below). |
| installRequires | no | A comma delimited list of Python packages the application requires. These packages will be added to the appropriate files (setup.py, etc.) |

