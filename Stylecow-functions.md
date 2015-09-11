The stylecow object has some static functions that you can use to create or manipulate the AST.

## Basic functions

### stylecow.cwd()

Get or set the current working directory. This path will be used to resolve all relative paths (for example, to import css files, etc). By default it's the same value than node's `process.cwd()`.

```js
var cwd = stylecow.cwd(); //getter

stylecow.cwd(__dirname); //setter
```

### stylecow.loadNpmModule()

Import npm modules passing the stylecow object as argument. It's used on load plugins or other custom modules. Let's say we want to create a task to append a `?nocache` in all urls used in the css, to prevent the browser cache. First, we can create a module that insert this tasks in stylecow:

```js
module.exports = function (stylecow) {
    stylecow.addTask({
        filter: {
            type: 'Function',
            name: 'url'
        },
        fn: function (fn) {
            var urlString = fn.get('String');

            urlString.name += '?nocache=' + (new Date).getTime();
        }
    });
}
```
And to load this module:

```js
stylecow.loadNpmModule('./my-modules/nocache');
```

### stylecow.parse()

Parses a css string and returns the AST. This method has 4 arguments:

* **code**: The css code to parse
* **className**: The initial stylecow className used to parse. By default is "Root" but if you want to parse, for example, a css function, you must set "Function".
* **constructor**: By default is "create", but some classes have more than one constructor. For example, Function has two constructors: "create" and "createUrl" (because urls are special case)
* **filename**: The source's filename (if you want to include this code in the source map)

Example:

```js
var rgbaFunction = stylecow.parse('rgba( 12 , 34 , 198 , .53 )', 'Function');
rgbaFunction.toString(); //rgba(12, 34, 198, 0.53)

var urlFunction = stylecow.parse('url( imgs/ico.png )', 'Function', 'createUrl');
urlFunction.toString(); //url("img/ico.png")
```

### stylecow.parseFile()

Reads a file, parses the css code and returns the AST. It's the simplest way to load the css.

```js
var css = stylecow.parseFile('my-styles.css');
```

### stylecow.testCases()

Used to test plugins or stylecow itself. This function needs a folder with subfolders. Each subfolder is a test case and must have, at least a file called "input.css". The arguments available for this function are:

* **dir** The directory where the test cases are located.
* **test** The callback used for each test.
* **cases** An optional array of test cases you want to run (instead run all)

The callback receives an argument with the test info and other useful methods:

* **name** The test name (the name of the folder)
* **css** The ast of the "input.css" file
* **path()** A function to return a path relative to the current test case folder
* **readJson()** Reads and returns a json file
* **writeJson()** Converts an object to json and save to a file
* **read()** Reads a file and returns its content
* **normalize()** Normalize the endlines and trailing newlines of a string
* **write()** Saves a string in a file.

A simple example:

```js
var assert = require('assert');

stylecow.loadNpmModule('my-modules/awesome-module');

stylecow.testCases('my-tests', function (test) {
    stylecow.run(test.css);

    var result = test.css.toString();
    var expected = test.read('output.css');

    assert.equal(result, expected);
});
```

## Tasks related functions

### stylecow.minSupport()

Configure the minimum browser support needed. This value makes that some tasks won't be executed if they are not needed. The version number must be an integer or a float, values like "9.5.1" are not valid.

```js
stylecow.minSupport({
    explorer: 10,
    firefox: 30,
    chrome: 35,
    safari: 6,
    opera: 22,
    android: 4,
    ios: 6
});
```

### stylecow.addTask()

Add a new task to the tasks queue. A task is an object with the following properties:

* **forBrowsersLowerThan** An object with the max browser versions that need this tasks. If the `minSupport` config value is upper or equal, the tasks won't be executed.
* **forBrowsersUpperOrEqualTo** An object with the min browser versions that need this tasks. If the `minSupport` config value is lower, the tasks won't be executed.
* **filter** An object with the filter used to execute this tasks to the specific elements. See [.is()](https://github.com/stylecow/stylecow-core/wiki/The-API#is) for more information
* **position** It can ben "before" or "after" (by default, "after"). This defines whether the tasks is executed before or after the children elements.
* **fn** The function containing the task code. You can see [the API documentation](https://github.com/stylecow/stylecow-core/wiki/The-API) to know how manipulate css.

For example, here's a task to replace `::after` and `::before` for explorer < 9

```js
stylecow.addTask({
    forBrowsersLowerThan: {
        explorer: 9.0
    },
    filter: {
        type: 'PseudoElement',
        name: ['after', 'before']
    },
    fn: function (pseudoElement) {
        pseudoElement.replaceWith((new stylecow.PseudoClass).setName(pseudoElement.name));
    }
});
```

### stylecow.run()

Execute the tasks added previously.

```js
//parse the css file
var code = stylecow.parseFile('my-styles.css');

//load some modules with tasks and configure browser support
stylecow
    .loadNpmModule('./my-modules/module1')
    .loadNpmModule('./my-modules/module2')
    .minSupport({
        explorer: 10,
        firefox: 30,
        chrome: 35,
        safari: 6,
        opera: 22,
        android: 4,
        ios: 6
    });

//execute the tasks
stylecow.run(code);

//get the converted code
console.log(code.toString());
```