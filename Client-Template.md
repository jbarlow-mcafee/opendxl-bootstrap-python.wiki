# Overview

The "Application" template generates an OpenDXL "application". An application runs persistently and can
listen for DXL events and/or register DXL services.

This template is typically used to accomplish the following:
  * Execute a set of orchestration steps in response to receiving particular DXL event messages
  * Expose a DXL service that responds to incoming DXL request messages (request/response)

The name used to select the application template when invoking the OpenDXL Bootstrap application is `application-template`.

For example:

`python -m dxlbootstrap application-template config/application-template.config myapp-output`

# Configuration File

The configuration file required to generate an "application" using the `application-template` is detailed below. 

## Example

The following is an example of a valid `application-template` configuration file.

```
[Client]
name=myclient
fullName=My DXL Client
clientClassName=MyClient
copyright=Copyright 2017
;installRequires=
;includeExampleMethod=yes
```

## Client Section

The `[Client]` section is used to specify information about the client that is going to be generated.

| Name | Required | Description |
| -----|----------| ------------|
| name | yes | The name of the client (will be used for the Python package name) |
| fullName | yes | The full name of the client |
| clientClassName | yes | The name of the client class (Python class name) |
| copyright | no | Copyright information for the client |
| installRequires | no | A comma delimited list of Python packages the client requires. These packages will be added to the appropriate files (setup.py, etc.) |

# Output

The following file structure will be created in the specified output directory when the OpenDXL Bootstrap application is executed with the `application-template`.

Each of these files and directories are described in detail below.

```
<app-name>\
    __init__.py
    __main__.py
    app.py
    eventhandlers.py (if event handlers are defined in configuration)
    requesthandlers.py (if request handlers are defined in configuration)
config\
    <app-name>.config    
    dxlclient.config
    logging.config
doc\
    sdk\
        README.html
        index.rst
        ...
    conf.py
sample\
    basic\
        basic_sample.py
    common.py
    dxlclient.config    
dist.py
Dockerfile
LICENSE
MANIFEST.in
README
README.md
setup.py
```