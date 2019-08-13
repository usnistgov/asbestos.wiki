These URLs apply to the Proxy.  

The proxy has a base URL of http://host:port/proxy.  The URLs below are relative to this base.

### Channel control

    /channel

GET - list of channel IDs<br />
POST - create a channel. Posted JSON is described [here](External-Cache#channel-configuration).

    /channel/<id>

GET - get channel config<br />
DELETE - the channel

### Messages through a channel

    /fhir/<id>

messages to the channel identified by <id>. Supports GET/PUT/POST/DELETE.

### Channel logs

    /log/*

GET - a log entry.  

Each request to the proxy returns a custom header with a link to a log URL.  The returned document (HTML) describes all the tasks of the event.

    x-proxy-event: http://host:port/proxy/log/environment/testsession/resourceType/eventId

