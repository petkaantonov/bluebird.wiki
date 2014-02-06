**Error:** Promise.promisify for promisifying entire objects is deprecated. Use `Promise.promisifyAll` instead.

You got this this error because you've used `Promise.promisify` on an object, for example:

```js
var fs = Promise.promisify(require("fs"));
```

Instead, use [`Promise.promisifyAll`](https://github.com/petkaantonov/bluebird/blob/master/API.md#promisepromisifyallobject-target---object) :

```js
var fs = Promise.promisifyAll(require("fs"));
```
 