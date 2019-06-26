[Socket.IO, React and Node.js: Going Real-Time with WebSockets](https://www.valentinog.com/blog/socket-react/)

Excerpt

**The WebSocket protocol, Node.js and Socket.IO**
WebSocket is an internet communication protocol with a relevant interesting feature: it provides a full-duplex channel over a single TCP connection.

With WebSockets, a client and a server will be able to talk to each other in real time, like they were involved in a telephone call: once connected, a client will be able to receive data from the server, without any need to continuously refresh the web page. On the other hand the server will also be able to receive data in real time from the client inside the same connection.

What’s more interesting is the WebSockets ability to work with an event-driven model: both the server and the client can react to events and messages.

WebSockets opened up an entire world of opportunities for web developers. If you’re wondering how to implement this fantastic technology into your Node.js applications, well, the answer is Socket.IO, one of the most popular real-time engines for Node.js.

Socket.IO works by the means of Node.js events: you can listen for a connection event, fire up a function when a new user connects to the server, emit a message (basically an event) over a socket, and much more.

Socket.IO is used by countless companies and developers. It found its way through instant messaging applications, real-time analytics and monitoring, and it is used also for streaming and document collaboration.

However one thing to keep in mind is that Socket.IO is not an WebSocket implementation. The authors state that “Socket.IO indeed uses WebSocket as a transport when possible but a WebSocket client will not be able to connect to a Socket.IO server, and a Socket.IO client will not be able to connect to a WebSocket server”.

Besides that, the framework behaves exactly like WebSockets and here lies its power. With this in place and with a basic understanding of the Websocket protocol it’s time to get our hands dirty.

See link above for more information.