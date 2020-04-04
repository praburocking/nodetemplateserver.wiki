## services this node FrameWork provides:
* user-authentication
* payment via stripe
* external notification services like email
* internal notification services like slack(exception in schedulers are sent to the configured slack thread)
* scheduler 
* default DB connection with MongoDB

**NOTE: AS FOR NOW WE ONLY SUPPORT MONGODB**

### user-authentication:
For user authentication we use token-based authentication rather than the traditional session-based authentication, this is because we assume most of the node apps are a server-client model, (i.e) API server and js client like react, ember.
for authenticating a call you must pass the following header:

**`authorization: bearer <auth-token>`**

the auth-token will be issued to you when the user login, you can also auto deactivate the auth-token after a certain prefixed period.

once you are authenticated you can access the userid and username in 
* response.locals.userid
* response.locals.username


