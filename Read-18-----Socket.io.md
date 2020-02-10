# WebSocket

The WebSocket protocol, described in the specification RFC 6455 provides a way to exchange data between browser and server via a persistent connection. The data can be passed in both directions as “packets”, without breaking the connection and additional HTTP-requests.

WebSocket is especially great for services that require continuous data exchange, e.g. online games, real-time trading systems and so on.

**Once the socket is created, we should listen to events on it. There are totally 4 events:**

* open – connection established,
* message – data received,
* error – websocket error,
* close – connection closed.

## Extensions and subprotocols
There may be additional headers Sec-WebSocket-Extensions and Sec-WebSocket-Protocol that describe extensions and subprotocols.

For instance:

* Sec-WebSocket-Extensions: deflate-frame means that the browser supports data compression. An extension is something related to transferring the data, functionality that extends WebSocket protocol. The header Sec-WebSocket-Extensions is sent automatically by the browser, with the list of all extenions it supports.

* Sec-WebSocket-Protocol: soap, wamp means that we’d like to transfer not just any data, but the data in SOAP or WAMP (“The WebSocket Application Messaging Protocol”) protocols. WebSocket subprotocols are registered in the IANA catalogue. So, this header describes data formats that we’re going to use.



## Data transfer
WebSocket communication consists of “frames” – data fragments, that can be sent from either side, and can be of several kinds:

* “text frames” – contain text data that parties send to each other.
* “binary data frames” – contain binary data that parties send to each other.
* “ping/pong frames” are used to check the connection, sent from the server, the browser responds to these automatically.
* there’s also “connection close frame” and a few other service frames.


### What socket is io?

Socket.IO is a JavaScript library for realtime web applications. It enables realtime, bi-directional communication between web clients and servers. ... js, it is event-driven. Socket.IO primarily uses the WebSocket protocol with polling as a fallback option, while providing the same interface.


### Does socket IO use WebSocket?
It provides the Connection over TCP while Socket.io is a library to abstract the WebSocket connections. WebSocket doesn't have fallback options while Socket.io supports fallback. WebSocket is technology while Socket.io is a library for WebSockets.

### How do I upgrade socket IO?

* Download npm, the NodeJS Package Manager.
* Install npm.
* Open the terminal and execute the following command to install socket.io npm install socket.io.
* When you want to update it, execute the following command on the terminal npm update socket.io.

### Does socket IO use HTTP?

The premise on which your question seems to be based is that socket.io is a websocket library, which it isn't. ... Even when websockets can be used, the initial connection setup it done over HTTP. Also, a socket.io server will attach to an HTTP server so it can serve its own client code through /socket.io/socket.io.js .


### How many connections can socket IO handle?

Short answer: As much as you like, until you have so many users that scaling shouldn't be an issue. Longer answer: Node works on an event based system, meaning you could open 10,000 sockets, not send any messages through them, and get close to 0 processor time.


### How do I broadcast a message in socket IO?
To broadcast, simply add a broadcast flag to emit and send method calls. Broadcasting means sending a message to everyone else except for the socket that starts it. var io = require('socket.io').listen(80); io.sockets.on('connection', function (socket) { socket.broadcast.emit('user connected'); });


### How fast is socket IO?

Here we can see that the HTTP benchmark peaks at about~950 requests per second while Socket.io serves about ~3900 requests per second

