**PeerCDN** allows you to hook middleware for fetch event. Middleware can be object, class or anything that expose `get` property which is a `function`. It can also expose `put` property also as a `function`. For more information, see [Plugins](https://github.com/vardius/peer-cdn/wiki/Plugins).

## How does it work ?

Middleware will be called with a given [Strategy](https://github.com/vardius/peer-cdn/wiki/Strategies) up until one of them returns response different then `null`.

```javascript
// invoked for any requests passed to this router
PeerCDN.all("/", STRATEGIES.ordered, ...;

// will handle any request that match pattern
PeerCDN.get("/static/:wildcard", STRATEGIES.ordered, ...);
```

**PeerCDN** creates node tree for request paths. All middleware will be applied to the children nodes for a given path as well.

### Example Plugin as middleware:
```javascript
function (request)
{
   get: () => {
      // get response from cache etc

      // If this method returns response or anything
      // different then null next middleware will not be called
      // and response will be returned . by service worker
      return null;
   },
   put: response => {
      // cache response or smth
   }
}
```