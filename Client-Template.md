# Overview

The "Client" template generates an OpenDXL "client wrapper". The purpose of a client wrapper is to allow users to access the features of a DXL fabric (services and events) without having to focus on lower-level details such as message topics, message formats, etc.

Examples of existing client wrappers include:
  * [McAfee Threat Intelligence Exchange (TIE) DXL Python Client Library](https://github.com/opendxl/opendxl-tie-client-python)
  * [McAfee Active Response (MAR) DXL Python Client Library](https://github.com/opendxl/opendxl-mar-client-python)

The name used to select the client template when invoking the OpenDXL Bootstrap application is `client-template`.

For example:

`python -m dxlbootstrap client-template config/client-template.config myclient-output`

# Configuration File

The configuration file required to generate an "client" using the `client-template` is detailed below. 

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
| includeExampleMethod | no | Whether to include an example method in the client class that demonstrates wrapping a DXL service invocation. (defaults to "yes") |

# Output

The following file structure will be created in the specified output directory when the OpenDXL Bootstrap application is executed with the `client-template`.

Each of these files and directories are described in detail below.

```
<client-name>\
    __init__.py
    client.py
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
    dxlclient.config.dist
clean.py
dist.py
LICENSE
MANIFEST.in
README
README.md
setup.py
```