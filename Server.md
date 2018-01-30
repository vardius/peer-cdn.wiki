To make **[peer-cdn](https://github.com/vardius/peer-cdn)** work you need **signaling server**.
There is an easy setup, simply import server from **[peer-cdn](https://github.com/vardius/peer-cdn)**  package and use it with your node API.
```javascript
const express = require("express");
const PeerCdnServer = require("peer-cdn/server");

const app = express();

// setup your API...

const server = http.createServer(app);

// Setup peer-cdn signaling server
const appendPeerCdnServer = PeerCdnServer.default || PeerCdnServer;
appendPeerCdnServer(server);

server.listen(port, () => {
  // eslint-disable-next-line no-console
  console.log(`Server started at port ${port}`);
});

```