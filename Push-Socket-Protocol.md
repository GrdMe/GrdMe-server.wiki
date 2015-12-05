**NOTE:** Sockets are implemented using socket.io. For documentation beyond the protocol structure, visit [http://socket.io/docs/](http://socket.io/docs/)
#Connect to Server
1. Open a connection with the server

     ```javascript
     var socket = ioClient.connect({"server_url"});
     ```

2. Once a connection is established, push the clients authentication credentials to the server with message title "authentication"
     ```javascript
     socket.on('connect', function (data) {
         socket.emit('authentication', { username:{"auth_username"}, password:{"auth_password"};
     });
     ```
     *`auth_username` is of the form `base64(identityKey)|deviceId` where `base64(identityKey)` is your longterm public key base 64 encoded and `deviceId` is the device ID of the device you are making the request from.
     *`auth_password` is of the form `timestamp|signature(timestamp)` where timestamp is the current unix time as an integer and signature(timestamp) is a signature of the unix time from your longterm private key. 

 1. Open a connection with the server :

        ```c
        printf("Hello, World!");
        ```

   2. The key is to indent your fenced block by **(4 * bullet_indent_level)** spaces.
   3. Also need to put a separating newline above and below the fenced block.
