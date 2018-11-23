### HTTP
Hypertext Transfer Protocol (HTTP) is vastly important for the internet, as it's the way nearly all connected devices expect to communicate.  It is a method of grouping and separating data that is then packed up and sent to the address it's sent.  Once it arrives, it's unpacked and read into the receiving system.

I'll take a full HTTP string and break down the separate parts.

`http://www.example.com:3000/api/v1/categories?title=this&text=that`

The separate parts of this HTTP request are:

`http` - defines the protocol to use.

`www.example.com` - The URL the request is directed to.

`:3000` - defines a port to use, will use a default port if omitted.

`/api/v1/categories` - the local route in the server to call.

`?title=this&text=that` - The query to perform on the route.

### REST

HTTP includes different types of requests to send, standardized into Representational State Transfer (REST) verbs.  There are four types of requests:

`GET` - Retrieve information from a server, doesn't save anything to the server.
`POST` - Request the submitted info to be saved to the server.
`PUT` - `GET`s information from the server and `POST`s over it.
`DELETE` - Request that info be deleted from the server.

This type of communication is called being RESTful.  It is a standardization for communication to be used across protocols and languages, the above is simply how HTTP handles it.