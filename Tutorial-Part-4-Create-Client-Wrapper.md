The previous portion of this tutorial (["Create Application"](Tutorial-Part-3-Create-Application)) walked through the steps necessary to create an _application_ that exposes a [Geolocation](http://en.wikipedia.org/wiki/Geolocation) DXL service through the use of OpenDXL Bootstrap. 

Additionally, the _basic sample_ included with the generated _application_ was updated to invoke the Geolocation service. The majority of code in the updated sample is shown below:

```Python
request_topic = "/mycompany/service/geolocation/host_lookup"
req = Request(request_topic)

# Create dictionary with host to lookup and response format 
req_dict = {"format": "json", "host": "mcafee.com"}

# Convert dictionary to JSON and set as DXL request payload
MessageUtils.dict_to_json_payload(req, req_dict)

res = client.sync_request(req, timeout=30)
if res.message_type is not Message.MESSAGE_TYPE_ERROR:
    print "Response for geolocation_service_hostlookup: '{0}'".format(MessageUtils.decode_payload(res))
else:
    print "Error invoking service with topic '{0}': {1} ({2})".format(
        request_topic, res.error_message, res.error_code)
```

While not overly complex, there are several aspects of this code worth noting:

* ~8 lines are required to invoke the service (with error checking)
* The invoker must have knowledge of the DXL topic associated with the service (``/mycompany/service/geolocation/host_lookup``)
* The invoker must have knowledge of the payload format for the DXL request message associated with the service (JSON format, the fields, values associated with fields, etc.)
* Field values are not validated prior to sending to the server (valid output formats, etc.)
* When invoking the service a reasonable timeout must be specified (based on the service being invoked)
* Any errors resulting from the service invocation must be handled
* The invoker must have knowledge of the payload format for the DXL response message

All of the items listed above can be eliminated through the use of a _client wrapper_. The purpose of a client wrapper to allow users to access the features of a DXL fabric (services and events) without having to focus on lower-level details such as message topics, message formats, etc.

The remainder of this portion of the tutorial will focus on creating a client wrapper for the Geolocation service.

## Workspace Directory

The first step is to open a command prompt/shell in the workspace directory that was created in the previous portion of this tutorial (See, ["Create Workspace Directory"](Tutorial-Part-3-Create-Application#create-workspace-directory))

At this point the contents of the `opendxl-geolocation` directory should appear as follows:

```
opendxl-geolocation\
    app\
    application-template.config
```