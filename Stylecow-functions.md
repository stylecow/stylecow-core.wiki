The stylecow object has some static functions that you can use to create or manipulate the AST.

## Basic functions

### stylecow.parse()

Parses a css string and returns the AST. This method has 4 arguments:

* **code**: The css code to parse
* **className**: (optional) The initial stylecow className used to parse. By default is "Root" but if you want to parse, for example, a css function, you must set "Function".
* **parent**: (optional) The parent element that contains the css code. This is used in some cases to choose the best parsing method.
* **filename**: (optional) The source's filename if you want to include this code in the source map

Example:

```js
var rgbaFunction = stylecow.parse('rgba( 12 , 34 , 198 , .53 )', 'Function');
rgbaFunction.toString(); //rgba(12, 34, 198, 0.53)
```

### stylecow.parseFile()

Reads a file, parses the css code and returns the AST. It's the simplest way to load the css.

```js
var css = stylecow.parseFile('my-styles.css');
```

### stylecow.cssError()

Generate the css to print an error on the browser.

```js
try {
    var css = stylecow.parseFile('my-styles.css');
} catch (error) {
    css = stylecow.cssError(error);
}

console.log(css.toString());
```