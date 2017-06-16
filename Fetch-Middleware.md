**PeerCDN** allows you to hook middleware for fetch event. Middleware can be object, class or anything that expose `get` property which is a `function`. It can also expose `put` property also `function`.

## How does it work ?

Middlewares will be called in order they were given up until one of them returns response different then `null`.
If middlewares were implementing `put` method then all will be called up until this point.

### Example middleware structure:
```javascript
{
   get: () => {
      // get response from cache etc

      // If this method returns response or anything
      // different then null next middlewares will not be called
      // and response will be returned . by service worker
      return null;
   },
   put: response => {
      // cache response or smth
   }
}
```