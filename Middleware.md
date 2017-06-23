**PeerCDN** allows you to hook middleware for fetch event. Middleware can be object, class or anything that expose `get` property which is a `function`. It can also expose `put` property also as a `function`.

## How does it work ?

Middleware will be called in with a given *strategy* up until one of them returns response different then `null`.
For ordered strategy, if middleware were implementing `put` method then all will be called up until this point.

### Example middleware:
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