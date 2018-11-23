Authentication is a method of verifying the identity of a client to a server.  For web pages, the simplest form of authentication is called HTTP Basic Authentication.  It uses standard HTTP headers to transmit.  This is obviously not a way to secure a system, but it does prevent the back-and-forth kind of 'handshake' that would otherwise be needed.  It also prevents requiring things like session cookies or login pages where they aren't needed.

HTTP Basic Authentication is sent in the `WWW-Authenticate` header field.  If a client makes a request without this heading to an address that requires it, it will receive an `HTTP 401 Unauthorized` response.  If this is the case, the serve is expecting a username and password, separated by a comma and encoded in base64.  Here's an example constructing the Authentication header:

- Username `theUser` and password of `thePassword` is typed as `theUser:thePassword`.

- `theUser:thePassword` is encoded to base64, which is `dGhlVXNlcjp0aGVQYXNzd29yZA==`.

- The `WWW-Authenticate` header is filled out with `Authorization: Basic dGhlVXNlcjp0aGVQYXNzd29yZA==`

When the client sends a request with this header, it will be able to decode the username and password and authenticate the client for access.