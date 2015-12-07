Modules
========
* `/server.js` is the entry point of the code. It pulsing dependencies and makes the server begin listening at a port that is determined by the NODE_ENV variable.
* `/app/routes.js` contains all the handlers for specific URLs and HTTP methods. It exports these handler functions so that `/server.js` can route requests to them.
    * `/app/routeAuthorization.js` contains functions that are used in `/app/routes.js` to validate API request
* `/app/models` contains the database models that are used throughout the app