This class allows to create tasks cases and execute them. For example:

```js
var tasks = new stylecow.Tasks();

tasks
    .use(require('plugins/plugin1'))
    .use(require('plugins/plugin2'))
    .use(require('plugins/plugin3'))
    .use(require('plugins/plugin4'));

var css = stylecow.parseFile('styles.css');
tasks.run(css);

console.log(css.toString());
```

## Tasks related functions

### tasks.minSupport()

Configure the minimum browser support needed. This value makes that some tasks won't be executed if they are not needed. The version number must be an integer or a float, values like "9.5.1" are not allowed.

```js
tasks.minSupport({
    explorer: 10,
    edge: 12,
    firefox: 30,
    chrome: 35,
    safari: 6,
    opera: 22,
    android: 4,
    ios: 6
});
```

### tasks.addTask()

Add a new task to the tasks queue. A task is an object with the following properties:

* **forBrowsersLowerThan** An object with the max browser versions that need this tasks. If the `minSupport` config value is upper or equal, the tasks won't be executed.
* **forBrowsersUpperOrEqualTo** An object with the min browser versions that need this tasks. If the `minSupport` config value is lower, the tasks won't be executed.
* **filter** An object with the filter used to execute this tasks to the specific elements. See [.is()](https://github.com/stylecow/stylecow-core/wiki/The-API#is) for more information
* **position** It can ben "before" or "after" (by default, "after"). This defines whether the tasks is executed before or after the children elements.
* **fn** The function containing the task code. You can see [the API documentation](https://github.com/stylecow/stylecow-core/wiki/The-API) to know how manipulate css.

For example, here's a task to replace `::after` and `::before` for explorer < 9

```js
tasks.addTask({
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

### tasks.run()

Execute the tasks added previously.

```js
//parse the css file
var code = stylecow.parseFile('my-styles.css');

//load some modules with tasks and configure browser support
var tasks = new stylecow.Tasks();

tasks
    .use(require('./my-modules/module1'))
    .use(require('./my-modules/module2'))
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
tasks.run(code);

//get the converted code
console.log(code.toString());
```

### tasks.use()

To use npm modules to add tasks. The module must export a function that receives two arguments: the tasks instance and the stylecow object. Example:

```js
// plugins/my-plugin1.js
modules.exports = function (tasks) {
    tasks.addTasks({
        //here the task
    });
});
```
Now to use the module:
```js
var tasks = new stylecow.Tasks();
tasks.use(require('plugins/my-plugin1.js'));
```

### tasks.log()

Used to store messages by the tasks. This can be usefull to notify warnings, etc. This function accepts two arguments:

* **message** (string) the message to log
* **node** (object) The node element related with the message. This is used to store also the line and column number, and the css file path.

```js
var tasks = new stylecow.Tasks();
tasks.addTask({
    filter: {
        type: 'Function',
        name: 'url'
    },
    fn: function (fn) {
        tasks.log('new url() function found', fn);
    }
});
```

### tasks.getLogs()

Returns all logs stored. For example, with the previous example:

```js
tasks.getLogs().forEach(function (log) {
    console.log(log.message);
    console.log('line:' + log.line);
    console.log('column:' + log.col);
    console.log('file:' + log.file);
    console.log('---');
});
```