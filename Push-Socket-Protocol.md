**NOTE:** Sockets are implemented using socket.io. For documentation beyond the protocol structure, visit [http://socket.io/docs/](http://socket.io/docs/)
#Connect to Server
1. Open a connection with the server 
```javascript
var socket = ioClient.connect({"server_url"});
```