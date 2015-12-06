#Test Plan
The server is tested using the [jasmine-node testing framework](https://github.com/mhevery/jasmine-node) with the help of [SuperTest](https://github.com/visionmedia/supertest). This repository also uses [Travis CI](https://travis-ci.org/grdme/grd.me-server) for continues integration testing. In the /spec folder of the source code, there is a file containing tests for the APIs of the server (routeSpec.js), a file containing tests for the push sockets of the server (socketSpec.js), and a file containing functions that generate keys and authentication credentials to be used in testing (axolotlTestGenerator.js). Find all the testing code [here](https://github.com/grdme/grd.me-server/tree/master/spec).

#Test Cases
The test cases, in each file, follow the same structure. 

1. Axolotl prekeys, identityKeys, and authorization credentials are generated.
1. Authorization is attempted with valid credentials before registration, and is expected to fail.
1. The valid credentials are registered with the server.
1. Data structures on the server are tested to confirm that they reflect the registration.
1. Each API is accessed with invalid credentials. It is expected that authorization will be denied, and that the response will return an appropriate message about why authorization was denied. Several different sets of invalid credentials are used, and are intended to be a complete partition of all the possible credentials that could be submitted: 
    1. No credentials submitted.
    1. Empty strings submitted as username and password.
    1. Only the delimiter character is submitted as the username and password
    1. Valid username & password with invalid signature
    1. Valid username & password with valid signature, but a time too far in the future
    1. Valid username & password with valid signature, but a time too far in the past
1. Each API is accessed with valid credentials and bodies. Responses are tested against expected results.
1. Data structures on the server are tested to confirm that each API not only returned a successful response, but also behaved successfully. 
1. The identityKey is unregistered from the server.
1. Data structures are tested to confirm a successful removal.