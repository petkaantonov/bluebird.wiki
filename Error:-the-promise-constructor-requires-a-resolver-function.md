**Error**: the promise constructor requires a resolver function

You got this error because you used `new Promise()` or `new Promise(something)` without passing a function as the parameter. 

If you want to wrap an API with a promise manually, the correct syntax is:

```js
function wrapWithPromise(parameter) {
    return new Promise(function (resolve, reject) {
        doSomethingAsync({
              error:reject,
              success:resolve
        });
    });
}
```

Please consider reading [more about it](https://github.com/petkaantonov/bluebird/blob/master/API.md#core) and also consider checking out [automatic promisification](https://github.com/petkaantonov/bluebird/blob/master/API.md#promisification) as well as [`Promise.method`](https://github.com/petkaantonov/bluebird/blob/master/API.md#promisemethodfunction-fn---function)