The previous portions of this tutorial walked through the steps necessary to create an application and client that expose and access Geolocation lookup functionality via the DXL fabric. This portion of the tutorial walks through the steps necessary to package and distribute these components for use by others. 

> **NOTE:** The steps in this portion of the tutorial require the [Sphinx Python Document Generator](http://www.sphinx-doc.org/en/stable/) to be installed. 
>
> To install Sphinx, run the following command:
>
> `pip install sphinx`

## Create Application Distribution

In this step the redistributable packages for the application that exposes the Geolocation service will be created. 

### Create Distribution

To create the application distribution files, execute the following command from within the application directory (`opendxl-geolocation\app`):

`python dist.py`

The output should appear similar to the following:

```
Starting clean.
Cleaning directory: E:\work\dxl\opendxl-bootstrap-python\app\config
Cleaning directory: E:\work\dxl\opendxl-bootstrap-python\app\sample
Cleaning .pyc files
Starting dist.
Making dist directory: E:\work\dxl\opendxl-bootstrap-python\app\dist
Calling sphinx-apidoc
Creating file E:\work\dxl\opendxl-bootstrap-python\app\dist\doctmp\myapp.app.rst.

...

Making dist config zip

creating 'E:\work\dxl\opendxl-bootstrap-python\app\dist\myapp-python-dist-config-0.0.0.zip' and adding '.' to it
adding 'dxlclient.config'
adding 'logging.config'
adding 'myapp.config'
Removing E:\work\dxl\opendxl-bootstrap-python\app\dist\myapp-python-dist-0.0.0
removing 'E:\work\dxl\opendxl-bootstrap-python\app\dist\myapp-python-dist-0.0.0' (and everything under it)
```
