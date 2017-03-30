The previous portions of this tutorial walked through the steps necessary to create an application and client that expose and access Geolocation lookup functionality via the DXL fabric. This portion of the tutorial walks through the steps necessary to package and distribute these components for use by others. 

> **NOTE:** The steps in this portion of the tutorial require the [Sphinx Python Document Generator](http://www.sphinx-doc.org/en/stable/) to be installed. 
>
> To install Sphinx, run the following command:
>
> `pip install sphinx`

## Create Application Distribution

In this step the redistributable package containing the application that exposes the Geolocation service will be created. 

### Change to the application directory

Change to the root of the application directory:

`cd opendxl-geolocation\app`

### Create Distribution

Execute the following command to create the application distribution files:

`python dist.py`