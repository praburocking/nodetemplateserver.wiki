## services this node FrameWork provides:
* user-authentication
* payment via stripe
* external notification services like email
* internal notification services like slack(exception in schedulers are sent to the configured slack thread)
* scheduler 
* default DB connection with MongoDB

for every service, we have mentioned the required constants in 'settings.js' and tried to take its value from env. you can directly mention those corresponding values config.js or define the value in '.env'. we recommend using the later.

**NOTE: AS FOR NOW WE ONLY SUPPORT MONGODB**


### user-authentication:


For user authentication we use token-based authentication rather than the traditional session-based authentication, this is because we assume most of the node apps are a server-client model, (i.e) API server and js client like react, ember.
For authenticating an Http call you must pass the following header:

**`authorization: bearer <auth-token>`**

By default, all the endpoints are authenticated but you can make an endpoint unauthenticated, (i.e) we will not check authentication token for those endpoints.

make an endpoint unauthenticated:
add it to **exclude_url in settings.js**

the auth-token will be issued to you when the user login, you can also auto deactivate the auth-token after a certain prefixed period.

once you are authenticated you can access the userid and username in 
* response.locals.userid
* response.locals.username

user authentication features(end points):
* login
* logout
* signup
* forgotpassword
* verifyUser

for all the below features you can edit the end-points in app.js

**login:**

`default-end-point                      : /api/login`

`is_authorization_header_needed : no`

`response                       :`

`request`


**logout:**

`default-end-point :/api/logout`

`is_authorization_header_needed : yes`

`response : `

`request  : `


**signup:**

`default-end-point :/api/signup`

`is_authorization_header_needed : no`

`response : `

`request  : `


user table has the following properties:

* username  -  String
* email     -  String
* passwordHash-String
* isVerfied   -Boolean

you can add additional info to user properties via services->authorization->model->user->userSchema

authorization tokens are stored in authorization->model->authorization.js




