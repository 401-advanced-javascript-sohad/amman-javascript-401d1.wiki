# Authentication Protocol
OAuth

* connecting through someone else (connecting via facebook)

* logging in AND giving access (ex to facebook)

* app then becomes you (ex can post AS you in facebook)

* both authentication and authorization

* user asks for access => gets sent to Google to get permission => grants permission => google sends server a "code." => server sends Google Token Server the 'code' => Google Token Server agrees that it is valid => Google token server sends a token back => server sends the token to the google server to act just like the user

* that token makes the server the user


# OAuth2

* Open authentication protocol
* Using someone else's login system as a facade over your own
* The two systems are linked together, but our side determines the linking
* When you log in with OAuth, you're logging in AND giving access
* The application you say yes to is now essentially you, in terms of the permissions it has
* Again: authentication is who, authorization is what.
* OAuth is BOTH Process (this is specific to google, but others will have some differences):
* user/client > server > link > google > popup > yes > google > google sends code > server > server sends code > google token server > google token server sends token > server > server sends token and query > google+ service > token allows server to access services like it's you (token must be sent with every request) > google+ server sends back info > server processes info > server sends processed info > client/user
* This will be made up of a bunch of superagent calls 



# Three authentications

* Basic Auth - username/ password and token
* Oauth - token
* Bearer - token

# www-server

* creates a link to a popup or login form

# in auth server

* .get('/oauth') => google class this path -- 'doGoogle()' => handshakes => get data objects (cat pics) => in model - add user and send a token
**CLI command to see DB: db.users.find().pretty()**