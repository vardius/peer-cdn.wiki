**[peer-cdn](https://github.com/vardius/peer-cdn)** allows you to register all assets or pick only specific one.
Currently only available methods are `GET`, other request will not be handled.

**[peer-cdn](https://github.com/vardius/peer-cdn)** creates nodes tree for request paths. All middleware will be applied to the children nodes for a given path as well. Meaning: Router will automatically handle all children routes. For example if you register `/js` route and browser will try to fetch `/js/main.ja` this will match its parent route's handler.

```javascript
const middlewares = []; // array of your middleware

// invoked for any requests passed to this router
PeerCDN.GET("/", STRATEGIES.ordered, ...middlewares);

// will handle any request that match pattern
PeerCDN.get("/static/:wildcard", STRATEGIES.ordered, ...);
```