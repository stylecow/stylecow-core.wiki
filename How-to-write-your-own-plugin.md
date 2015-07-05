Creating a plugin for stylecow is very easy. A plugin is only a task or some tasks that transform the ast code according to your needs using [the API](https://github.com/stylecow/stylecow-core/wiki/The-API). For example, let's create a plugin that searches for all functions called `image-url()` and replaces for `url()` fixing the paths of the images:

```js
// my-plugins/image-url.js

module.exports = function (stylecow) {
    stylecow.addTask({
        fn: function (ast) {
            //search all image-url functions in the code
            ast.getAll({
                type: 'Function',
                name: 'image-url'
            })
            .forEach(function (fn) {
                //change the function name image-url -> url
                fn.name = 'url';

                //get the "String" that contains the url and prepend the images directory path
                var string = fn.get('String');
                string.name = '/assets/images' + string.name;
            });
        }
    });
};
```

## Tasks filtering elements:

The previous plugin works fine in most cases, but instead search for all "image-url" functions globally, is better to assign a "filter" to this tasks, so the task will be executed individually for each "image-url" found:

```js
module.exports = function (stylecow) {
    stylecow.addTask({
        filter: {
            type: 'Function',
            name: 'image-url'
        },
        fn: function (fn) {
            //change the function name image-url -> url
            fn.name = 'url';

            //get the "String" that contains the url and append the images directory path
            var string = fn.get('String');
            string.name = '/assets/images' + string.name;
        }
    });
};
```

The "filter" property is used to filter the elements of the css that execute this task. If it's not defined (as in the first example) it will be executed in the root element. But a good practice is to assign a filter to the tasks, to avoid conflicts with other tasks and for performance.

## Combining tasks

The tasks are executed recursively through all elements of the css. Each task can be executed before or after the children (by default is after). This means that, for example, if you have two tasks, one affects to functions and other to its arguments, the task affecting to functions will be executed when its arguments are converted (after its children).

Let's say, for example, we create two tasks. One search for all "brand-color" keyword and replace by "rgb(100, 150, 200)" (the rgba color value). Other task search for all functions named "no-red" and change the red value of rgb/rgba functions to 0.

In css code, we want this:

```css
.foo {
    color: brand-color;
    background: no-red(brand-color);
}
```

converted to this:

```css
.foo {
    color: rgb(100, 150, 200);
    background: rgb(0, 150, 200);
}
```

And here are the tasks:

```js
module.exports = function (stylecow) {
    
    // TASK: brand-color
    stylecow.addTask({
        filter: {
            type: 'Keyword',
            name: 'brand-color'
        },
        fn: function (keyword) {
            var rgb = stylecow.parse('rgb(100, 150, 200)', 'Function');

            keyword.replaceWith(rgb);
        }
    });

    // TASK: no-red
    stylecow.addTask({
        filter: {
            type: 'Function',
            name: 'no-red',
        },
        fn: function (fn) {
            fn.getAll({
                type: 'Function',
                name: ['rgb', 'rgba']
            })
            .forEach(function (rgb) {
                //change the first value of the first argument (the red value) to zero
                rgb[0][0].name = 0;
            });
        }
    });
};
```


As you can see, no conflicts occurred. When `no-red` function task is executed, the children of the functions are converted, so the `brand-color` is already replaced with the rgb value.