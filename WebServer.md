# Web Server

Ic9 ships with a web server called HttpServer. It uses the [Jetty Web Server](http://www.eclipse.org/jetty/) and implements other features such as WebSockets. HttpServer is a container server that you can use as-is or extend.

## Hello World Server

Here's an example of the simplest hello world web server. From the Ic9 shell type the following.
```
// Include the HttpServer object.
IC9> include ('net/HttpServer.js');

// Create a new server and bind to all addresses (0.0.0.0) on port 8080.
IC9> var sv = new HttpServer('0.0.0.0', 8080);

// Iplement the handle function.
IC9> sv.handle = function (req, res) { res.println('Hello World!'); }

// Start the server.
IC9> sv.start();
```
