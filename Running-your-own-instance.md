### Prerequisities - trivial
1. Linux
2. MongoDB
3. Node.js
4. 2GB of free space

### Prerequisities - less trivial
5. Cairo - it is used to render the map on a server. node-canvas module binds node.js to this library, so it is necessary to have it installed (it is installed on many, if not all, desktop installations, but if you want to get it on server, you may to follow [those instructions](https://github.com/Automattic/node-canvas/wiki/_pages)).

### Prerequisities - 3rd party
6. [Stormpath Account](https://api.stormpath.com/register) - Stormpath is a service that provides user management and have a very reasonable free quota.

### Running the tool
1. Checkout the code.
2. Modify `server/config/mongodbdata.js` and put there a connection string that allows for mongodb access. This step may be optional if you use out-of-the-box MongoDB, because default connection strings points to a default instance of MongoDB.
3. Modify `server/config/stormpathconfig.js` and put there your Stormpath credentials. This is a must have if you want anyone to be able to login into your service.
4. Run `npm start` and enjoy the tool at `http://127.0.0.1:8080`
5. Run `npm tests` to run tests.