## User accounts

Three options exist for managing user accounts; [Stormpath](https://api.stormpath.com/), "dev-only", custom.

###Stormpath
Out of the box, wardleymapstool is setup to use [Stormpath](https://api.stormpath.com/), a service that provides full user management (and has have a very reasonable free quota). To use this, it's necessary to [register](https://api.stormpath.com/register) your own account, and configure the API keys. Please be aware that Google+ social login requires additional stormpath configuration and will not work out of the box.

### "dev-only"
For the ease of development, you can choose to skip all user account features. To configure this option create a top level `config.json` with the value

    {
        "userProvider": "os"
    }

In this mode, all maps will be saved with the USERID of the process running the server.

### Custom
You can write your own user-provider, say for corporate directory integration. Details at [custom-user-provider]


## Docker
This is useful if you want to just try the tool out and get it running in your environment in no time. Follow steps listed below:

    git clone https://github.com/cdaniel/wardleymapstool.git
    cd wardleymapstool
    $EDITOR server/config/stormpathconfig.js # <- put your stormpath keys there
    docker build -t wmaps/init .
    docker run -p 8080:8080 -t  -i wmaps/init

and then enjoy the tool in your browser: [http://127.0.0.1:8080/](http://127.0.0.1:8080/)

## Development setup - manual install

### Prerequisities - trivial
1. Linux
2. MongoDB
3. Node.js
4. 2GB of free space

### Prerequisities - less trivial
5. Cairo - it is used to render the map on a server. node-canvas module binds node.js to this library, so it is necessary to have it installed (it is installed on many, if not all, desktop installations, but if you want to get it on server, you may to follow [those instructions](https://github.com/Automattic/node-canvas/wiki/_pages)).

### Running the tool
1. Checkout the code.
2. Modify `server/config/mongodbdata.js` and put there a connection string that allows for mongodb access. This step may be optional if you use out-of-the-box MongoDB, because default connection strings points to a default instance of MongoDB.
3. Modify `server/config/stormpathconfig.js` and put there your Stormpath credentials. This is a must have if you want anyone to be able to login into your service.
4. Run `npm start` and enjoy the tool at `http://127.0.0.1:8080`
5. Run `npm tests` to run tests.