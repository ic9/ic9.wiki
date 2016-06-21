# Web Server

Ic9 ships with a web server called HttpServer. It uses the [Jetty Web Server](http://www.eclipse.org/jetty/) and implements other features such as WebSockets. HttpServer is a container server that you can use as-is or extend.

For reference here are some related API docs.
* [HttpServer](http://rsv-code.github.io/ic9/js/HttpServer.html)
* [HttpServerRequest](http://rsv-code.github.io/ic9/js/HttpServerRequest.html)
* [HttpServerResponse](http://rsv-code.github.io/ic9/js/HttpServerResponse.html)
* [HttpSession](http://rsv-code.github.io/ic9/js/HttpSession.html)
* [HttpWebsocket](http://rsv-code.github.io/ic9/js/HttpWebsocket.html)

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

Now if you navigate to http://localhost:8080 you should see something like this.

![Screen Shot Hello World](https://github.com/ic9/ic9/wiki/img/WebServer/HelloWorld.png)

To quit the server do a ctrl-c.


## The Request object

Let's modify the example above just slightly and instead of printing hello world, we'll print the request information in JSON format.

```
IC9> sv.handle = function (req, res) { res.println(req.jstr()); };
```

When viewing in the browser now we get all the request information. This can be quite handy for testing.

![Screen Shot Hello World](https://github.com/ic9/ic9/wiki/img/WebServer/HelloWorldPrintReq.png)


## Extending HttpServer Object

Below is an example of extending the HttpServer object. This can be handy if you
want to build components in an object oriented way.

MyServer.js:
```
// Include the HTTP server object.
include ('net/HttpServer.js');

/**
 * Creates a new instance of MyServer.
 */
function MyServer (Host, Port) {
	// Call parent constructor with this and expected args.
	HttpServer.call(this, Host, Port);
}
MyServer.prototype = new HttpServer;

/**
 * Override the handle method. This is called by the server
 * to handle any requests.
 */
MyServer.prototype.handle = function (req, res) {
	// Print the request to standard out.
	console.log(req.jstr());

	// Send some content back to the browser.
	res.println("<html><head><title>My Server</title></head><body><h1>Hi there!</h1></body></html");
};

MyServer.prototype.constructor = MyServer;


// Instantiate my server and start it.
var srvr = new MyServer('0.0.0.0', 8080);
srvr.start();
```

To run this script simply copy the contents and save them as MyServer.js. Then just invoke it.

```
$ ic9 MyServer.js
```

You'll notice this time we respond back with a small HTML page and still print the request object to the terminal.
