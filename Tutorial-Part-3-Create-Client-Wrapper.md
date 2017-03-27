The previous portion of this tutorial (["Create Application"](Tutorial-Part-3-Create-Application)) walked through the steps necessary to create an _application_ that exposes a [Geolocation](http://en.wikipedia.org/wiki/Geolocation) DXL service using OpenDXL Bootstrap. Additionally, the _basic sample_ included with the generated _application_ was updated to invoke the Geolocation service. The majority of code in the updated sample is shown below:

```Python
# Send request that will trigger request callback 'geolocation_service_hostlookup'
request_topic = "/mycompany/service/geolocation/host_lookup"
req = Request(request_topic)
MessageUtils.encode_payload(req, "geolocation_service_hostlookup request payload")
res = client.sync_request(req)
if res.message_type is not Message.MESSAGE_TYPE_ERROR:
    print "Response for geolocation_service_hostlookup: '{0}'".format(MessageUtils.decode_payload(res))
else:
    print "Error invoking service with topic '{0}': {1} ({2})".format(
        request_topic, res.error_message, res.error_code)
```