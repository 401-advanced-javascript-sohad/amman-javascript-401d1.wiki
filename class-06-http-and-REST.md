

**# REST**
* Representational

* State

* Transfer

* works like HTTP

* works by giving commands and data to the server

* HTTP is the vehicle for REST



# **HTTP**
** Browser can only do GET and POST - Directly from Browser to Server, you can only use GET or POST

* GET - stuff on outside of envelope

* POST - stuff on the inside of the envelope

* PUT - replaces a record -end result is the same as PATCH

* PATCH - updates a record

* DELETE/DESTROY - use DESTROY on the server but HTTP is called DELETE



# ****HTTP => REST verbs****
# ****GET => READ****
# ****POST => CREATE****
# ****PUT/PATCH => UPDATE****
# ****DELETE/DESTROPY => DELETE****


# **API**


* API = a way for REST to work

* a server that some dev has put up in front of a database to allow access to the data indirectly

* json server = lets you make an API out of nothing ex:






HTTP PIE

* lets you run a text based browser in the terminal b/c browser won't let you put or delete

new terminal window: http http://localhost:3000/posts

* http DELETE :3000/posts/1 - it assumes localhost so don't need to write it. will allow you to delete this resource from the server


echo "john" => "john" echo '{"title":"weatherin seattle","author":"brooke","article":"it sucks"}' | http POST :3000/posts

* take output of stuff on the left of the pipe to the stuff on the right
* will automatically createe an ID

echo '{"title":"WEATHER in seattle","author":"brooke","article":"it sucks"}' | http PUT :3000/posts/3 - 3 is the id that I want to update
* will update the previous entry