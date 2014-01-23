This page will contain snippets and examples of common tasks done with promises.

###Reading directory and sub-directory contents recursively

This example will read the input directory for its files and sub-directories recursively and returns a promise that will resolve to an array of all the files found.

```js
var Promise = require("bluebird");
var fs = Promise.promisifyAll(require("fs"));
var Path = require("path");

function readDir(dirName) {
    return fs.readdirAsync(dirName).map(function (fileName) {
        var path = Path.join(dirName, fileName);
        //The stat result will not contain the path info
        //so we need to propagate it manually
        return Promise.props({
            path: path,
            stat: fs.statAsync(path)
        });
    }).map(function (file) {
        if (file.stat.isDirectory()) {
            return readDir(file.path);
        }
        return file.path;
    }).reduce(function (a, b) {
        return a.concat(b);
    }, []);
}

readDir("./mydir").then(function(v){
    console.log(v.join("\n"));
});
```

With the directory structure:

    /mydir
        file1.txt
        file2.txt
        /deeper
            depths.txt
        /deeper2
            /even_deeper
            deep_file.txt

The example will print:

    $ node snippet.js
    mydir/deeper/depths.txt
    mydir/deeper2/deep_file.txt
    mydir/deeper2/even_deeper/really_deep_file.txt
    mydir/file1.txt
    mydir/file2.txt

**Performance considerations**

There is some redundancy in that 2 function objects are created over and over and are not being used for their identities. We could hoist them out. The optimized code will look like:

```js
function flatten(a, b) {
    return a.concat(b);
}

function directoryOrFile(pathAndStat) {
    if (pathAndStat[1].isDirectory()) {
        return readDir(pathAndStat[0]);
    }
    return pathAndStat[0];
}

function readDir(dirName) {
    return fs.readdirAsync(dirName).map(function (item) {
        var path = Path.join(dirName, item);
        //The stat result will not contain the path info
        //so we need to propagate it manually
        return Promise.join(path, fs.statAsync(path));
    }).map(directoryOrFile).reduce(flatten, []);
}
```

