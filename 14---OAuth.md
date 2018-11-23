OAuth is a method of authorization that's used to permit access across different systems.  An example is signing in to Heroku with a Github account to allow Heroku to access all of that users repositories automatically.  

A client will make a request to a service it wants to access, and receives a code from them.  That code is taken to that service's authorization server, which exchanges it for an access token.  Once the client has that token, it can be used to sign-in for the service and receives access.  At this point, the service can then add the new user to they're own database of authorized users.

Once that is done, the next time the client tries to access the service it already has they're credentials on file and can authorize them locally.