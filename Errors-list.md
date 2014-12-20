**WIP**

 - [Error: Promise.promisify called on an object](https://github.com/petkaantonov/bluebird/wiki/Error:-Promise.promisify-called-on-an-object)
 - [Error: the promise constructor requires a resolver function](https://github.com/petkaantonov/bluebird/wiki/Error:-the-promise-constructor-requires-a-resolver-function)
 - [Error: the promise constructor cannot be invoked directly](https://github.com/petkaantonov/bluebird/wiki/Error:-the-promise-constructor-cannot-be-invoked-directly)
 - [Error: expecting an array, a promise or a thenable](https://github.com/petkaantonov/bluebird/wiki/Error:-expecting-an-array,-a-promise-or-a-thenable)
 - [Error: generatorFunction must be a function](https://github.com/petkaantonov/bluebird/wiki/Error:-generatorFunction-must-be-a-function)
 - [Error: fn must be a function](https://github.com/petkaantonov/bluebird/wiki/Error:-fn-must-be-a-function)
 - [Error: cannot enable long stack traces after promises have been created](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-enable-long-stack-traces-after-promises-have-been-created)
 - [Error: cannot get fulfillment value of a non-fulfilled promise](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-get-(fulfillment-value-or-rejection-reason)-of-a-non-(fulfilled-or-rejected)-promise)
 - [Error: cannot get rejection reason of a non-rejected promise](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-get-(fulfillment-value-or-rejection-reason)-of-a-non-(fulfilled-or-rejected)-promise)
 - [Error: the target of promisifyAll must be an object or a function](https://github.com/petkaantonov/bluebird/wiki/Error:-the-target-of-promisifyAll-must-be-an-object-or-a-function)
 - [Error: circular promise resolution chain](https://github.com/petkaantonov/bluebird/wiki/Error:-circular-promise-resolution-chain)
 - [Error: cannot await properties of a non-object](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-await-properties-of-a-non-object)
 - [Error: expecting a positive integer](https://github.com/petkaantonov/bluebird/wiki/Error:-expecting-a-positive-integer)
 - [Error: A value was yielded that could not be treated as a promise](https://github.com/petkaantonov/bluebird/wiki/Error:-A-value-was-yielded-that-could-not-be-treated-as-a-promise)
 - [Error: cannot await properties of a non object](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-await-properties-of-a-non-object)
 - [Error: cannot enable long stack traces after promises have been created](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-enable-long-stack-traces-after-promises-have-been-created)
 - [Error: cannot get (fulfillment value or rejection reason) of a non (fulfilled or rejected) promise](https://github.com/petkaantonov/bluebird/wiki/Error:-cannot-get-(fulfillment-value-or-rejection-reason)-of-a-non-(fulfilled-or-rejected)-promise)
 - [Error: Cannot promisify an API that has normal methods](https://github.com/petkaantonov/bluebird/wiki/Error:-Cannot-promisify-an-API-that-has-normal-methods)
 - [Error: Catch filter must inherit from Error or be a simple predicate function](https://github.com/petkaantonov/bluebird/wiki/Error:-Catch-filter-must-inherit-from-Error-or-be-a-simple-predicate-function)

Script to extract links from the right sidebar

```js
function mapit(text, link) {
    return " - [" + text + "]("+link+")"
}

$(".wiki-pages[data-filterable-for=wiki-pages-filter] a").map(function() {
    return mapit($(this).text(), $(this).prop("href"));
}).toArray().join("\n");
```