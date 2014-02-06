**Error:** cannot enable long stack traces after promises have been created.

You are getting this method because you are calling `Promise.longStackTraces` after a promise has been created.

When using `longStackTraces` the first line in your code after requiring Bluebird should be:

    Promise.longStackTraces()

See [the API page about `longStackTraces`](https://github.com/petkaantonov/bluebird/blob/master/API.md#promiselongstacktraces---void)


Info: Since `longStackTraces` has a performance penalty, in order to prevent that penalty in normal code Bluebird either captures longStackTraces or doesn't, otherwise we'd have to constantly 'check'.