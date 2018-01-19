**This is work in progress!**

The main idea of **PeerCDN** is to use **WebRTC** and **Service Worker** to allow assets such ass *scripts*, *images*, *videos*, *styles* and other files to be shared between peers reducing server usage.

By importing `peer-cdn` into your service worker you get the access to exported `PeerCDN` class, [Plugins](https://github.com/vardius/peer-cdn/wiki/Plugins) and [Strategies](https://github.com/vardius/peer-cdn/wiki/Strategies).

**PeerCDN** allow you to register listeners and add middleware to fetch event. For more information, see [Middleware](https://github.com/vardius/peer-cdn/wiki/Middleware).

### Example
```javascript
(function () {
  "use strict";

  self.importScripts("/vendor/peer-cdn.min.js");

  const cachePlugin = new CachePlugin({ version: 1 });
  const peerPlugin = new PeerPlugin({
    servers: {
      iceServers: [
        {
          url: "stun:74.125.142.127:19302"
        }
      ]
    },
    constraints: {
      ordered: true
    }
  });
  const networkPlugin = new NetworkPlugin();

  function run() {
    const cdn = new PeerCDN();
    cdn.all("/", STRATEGIES.ordered,
      // all of the following plugins are required
      cachePlugin.getMiddleware(),
      peerPlugin.getMiddleware(),
      networkPlugin.getMiddleware()
    );
    cdn.register();
  }

  run();
})();
```

You may create and add other plugins and middleware. But the 3 default plugins should always be present.

**CachePlugin**

Is responsible to store the selected assets in browser cache

**PeerPlugin**

Is responsible to get/share assets with peer to peer `WebRTC` connection.
In case of reducing the memory usage this plugins uses *CachePlugin* stored assets when seeding.

**NetworkPlugin**

Is responsible to initially download assets from server