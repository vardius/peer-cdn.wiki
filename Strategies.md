There are currently two strategies:

### 1. [Ordered](https://github.com/vardius/peer-cdn/blob/master/src/router/Middleware.js#L4)
Ordered strategy calls middleware in order up until the first one returns response.
### 2. [Fastest](https://github.com/vardius/peer-cdn/blob/master/src/router/Middleware.js#L3)
Ordered strategy calls every middleware and the fastest response will be used.