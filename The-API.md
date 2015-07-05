## Traversing

### .is

Check whether the element matches with the provided conditions. The conditions are defined in an object with the following properties:

* **type:** to test the element type (Rule, Declaration, Function, etc)
* **name:** to test the element name (some elements like Rule or Selector don't have name)
* **vendor:** to test the element vendor prefix
* **string:** to test the stringified element

Usage example:

```css
body {
    border-radius: 3px;
    font-size: 1em;
    border-color: rgba(2, 34, 255, 0.5);
    border-radius: 4px;
}
```

```js
//Get the first declaration:
var declaration = code.get('Declaration');

//Use an object to check conditions:
console.log(declaration.is({
    type: 'Declaration',
    name: 'border-radius'
}));
// true

//You can use a string to check only the type
console.log(declaration.is('Declaration'));
// true

//Check the stringify object
console.log(declaration.is({
    string: 'border-radius: 3px;'
}));
// true

//Check the stringify object
console.log(declaration.is({
    string: 'border-radius: 4px;'
}));
// false

//Use arrays to search between various values:
console.log(declaration.is({
    name: ['border-radius', 'font-size']
}));
// true

//Or even a regular expression:
console.log(declaration.is({
    name: /^border-/
}));
// true
```

### .getChildren()

Returns an array with the direct children of an object. You can provide a filter to return only the children matching with some conditions.

```css
body {
    color: blue;
}

@media (min-width: 200px) {
    body {
        color: red;
    }
}
@font-face {
    font-family: 'myFont';
    src: url(myfont.woff);
}
```

```js
//Get all children:
var result = code.getChildren();

console.log(result.length); //3

//Get only the objects of type "AtRule"
var result = code.getChildren('AtRule');

console.log(result.length); //2

//Get only the @media objects:
var result = code.children({
    type: 'AtRule',
    name: 'media'
});

console.log(result.length); //1
```

### .getChild()

It's like `.getChildren()` but returns the first result found instead an array with all elements, and of course, you can provide a filter.

### .hasChild()

Returns `true` if the object has at least one child matching with the filter. For example:

```css
body {
    border-radius: 3px;
    font-size: 1em;
}
```

```js
var ruleBlock = code.firstChild('Block');

//Check if the rule block has a "border-radius" statement
ruleBlock.hasChild({type: 'Declaration', name: 'border-radius'}); //true

//Check if the rule has a "color" statement
ruleBlock.hasChild({type: 'Declaration', name: 'color'}); //false
```

### .getSiblings()

Returns an array with the siblings of the an object. You can provide a filter to return only the siblings matching with some conditions.


### .getSibling()

It's like `getSiblings()` but returns the first element found.

### .hasSibling()

Check whether the element has, at least, one sibling matching with the filter.


### .getAll()

It's like `.getChildren()` but search recursively in cascade and returns an array with all results found.

```css
body {
    color: blue;
}
p {
    border-radius: 3px solid blue;
    background: linear-gradient(blue, red);
}
```

```js
//Search all keywords named "blue" and change to "green":
code.getAll({
    type: 'Keyword',
    name: 'blue'
}).forEach(function (keyword) {
    keyword.name = 'green';
});

//Get the result code:
console.log(code.toString());
/*
body {
    color: green;
}
p {
    border-radius: 3px solid green;
    background: linear-gradient(green, red);
}
*/
```

### .get()

It's like `.getAll()` but returns the first element found.

### .has()

Returns `true` if the object has at least one element matching with the filter. It's like `.hasChild()` but search recursively in all descendents

### .prev()

Returns the inmediate preceding sibling of the element. For example:

```css
body {
    color: blue;
    font-family: Arial;
    border: solid 1px red;
}
```

```js
//Search the font-family declaration:
var declaration = code.get({
    type: 'Declaration',
    name: 'font-family'
});

//Get the previous sibling
var prev = declaration.prev();

console.log(prev.toString()); // "color: blue"
```

### .next()

It's like `.prev()` but returns the inmediate following sibling of the element.

### .getParent()

Returns the parent element. This function accepts a filter to return the first parent matching. For example:

```css
body {
    border: solid 1px red;
}
```

```js
//Search the "red" keyword:
var red = code.get({
    type: 'Keyword',
    name: 'red'
});

//Get the inmediate parent:
console.log(red.getParent().type); // Value

//Get the declaration parent:
console.log(red.getParent('Declaration').type); // Declaration
```

## Manipulation

### .clone()

Creates a deep clone of the object (with all children)

```css
body {
    border-radius: 1px;
}
```

```js
//Get the border-radius declaration:
var declaration = code.get({type: 'Declaration', name: 'border-radius'});

//Clone the declaration
var cloned = declaration.clone();
cloned.name = '-moz-border-radius';

console.log(declaration.toString()); // border-radius: 1px;
console.log(cloned.toString()); // -moz-border-radius: 1px;
```

### .cloneBefore()

Creates a deep clone of the object and insert as a sibling before the object.

```css
body {
    border-radius: 1px;
}
```

```js
//Get the border-radius declaration:
var declaration = code.get({type: 'Declaration', name: 'border-radius'});

//Clone the declaration, insert before and change the name:
declaration.cloneBefore().name = '-moz-border-radius';

console.log(code.toString());

/*
body {
    -moz-border-radius: 1px;
    border-radius: 1px;
}
*/
```

### .cloneAfter()

It's like `.cloneBefore` but insert the cloned element after.

### .push()

It's like Array.prototype.push but with two differences:

* Only one argument is allowed (`element.push(arg1, arg2, arg3)` is not valid)
* Only stylecow elements are allowed (`element.push("string")` will fail)

```js
//Creates a new declaration
var declaration = stylecow.parse('font-family: Arial', 'Declaration');

//Creates a new value
var value = stylecow.parse('sans-serif', 'Value');

//Push the value into the declaration
declaration.push(value);

console.log(declaration.toString()); // font-family: Arial, sans-serif;
```

### .unshift()

It's like Array.prototype.unshift but with the same differences than `.push()`.


### .splice()

It's like Array.prototype.splice but with the same differences than `.push()`.

### .before()

Adds new children as siblings after or before the object.

```css
body {
    border-radius: 1px;
}
```
```js
//Get the border-radius declaration:
var declaration = code.get({type: 'Declaration', name: 'border-radius'});

//Insert a new element before:
declaration.before(stylecow.parse('color: blue', 'Declaration'));

console.log(code.toString());
/*
body {
    color: blue;
    border-radius: 1px;
}
*/
```

### .after()

It's like `.before()` but insert the element after.

### .replaceWith()

Replaces the current object with a new one.

```css
body {
    font-size: 1em;
    color: blue;
}
```

```js
//Get the color declaration:
var declaration = code.get({type: 'Declaration', name: 'color'});

//Replace the declaration by other:
declaration.replaceWith(stylecow.parse('background: red', 'Declaration'));

console.log(code.toString());
/*
body {
    font-size: 1em;
    background: red;
}
*/
```

### .remove()

Removes the element.

```css
body {
    font-size: 1em;
    color: blue;
}
```

```js
//Get the color declaration:
var declaration = code.get({type: 'Declaration', name: 'color'});

//Remove it
declaration.remove();

console.log(code.toString());
/*
body {
    font-size: 1em;
}
*/
```

### .detach()

Detach the element from its parent. It's similar to `.remove()` but it less destructive and in some cases is better for performance (`.remove()` destroy the object and it's children recursively).

### .empty()

Removes all children of the element.

```css
body {
    font-size: 1em;
    color: blue;
}
```

```js
//Empty the rule
code.get({type: 'Rule'}).empty();

console.log(code.toString());
/*
body {
}
*/
```

## Miscelaneous

### .toArray()

Returns an array with all children of the element as a string.

```css
body {
    background: rgba(100, 150, 200, 0.5);
}
```

```js
//Get the rgba function:
var rgba = code.get({type: 'Function', name: 'rgba'});

console.log(rgba.toArray());
/*
['100', '150', '200', '0.5']
*/
```

### .toAst()

Returns the ast representation of the css code. Useful for debug purposes

### .setData() | .getData() | .getAllData()

Saves arbitrary data in the element. This data can be recovered in the cascade tree for any of its children.

`.getData()` returns the first value found in its parents. `.getAllData()` returns all values found.

This is used by the parser to save the source of each element (original filename, line and column number). It's used also by some plugins to save variables or other stuff.

```css
body {
    color: blue;

    p {
        font-family: Arial;

        strong {
            font-weight: bold;
        }
    }
}
```
```js
//Save a value in the root
code.setData('bar', 'foo');

//Save other value in the first declaration
code.get('Declaration').setData('bar', 'foo2');

//Select the font-weight declaration:
var font_weight = code.get({type: 'Declaration', name: 'font-weight'});

console.log(font_weight.getData('bar')); //foo2
console.log(font_weight.getAllData('bar')); //[foo, foo2]
```

### .index()

Returns the (zero based) index position of the element in its parent. If the element has not parent, returns `-1`

```css
body {
    color: blue;
    background: red;
}
```
```js
console.log(code.get({type: 'Declaration', name: 'color'}).index());
// 0

console.log(code.get({type: 'Declaration', name: 'background'}).index());
// 1
```

### .setName()

Change the name of the element. Not all elements have a name. [See the elements lists](https://github.com/stylecow/stylecow-parser/wiki/The-stylecow-AST#types-of-elements) for details.

```css
body {
    border-radius: 1px;
}
```

```js
//Change the name of the "body" type selector
code
    .get({
        type: 'TypeSelector',
        name: 'body'
    })
    .setName('div');

console.log(code.toString());
/*
div {
    border-radius: 1px;
}
*/
```

### .setVendor()

Change the vendor prefix of the element. Not all elements can have a vendor prefix

```css
body {
    border-radius: 1px;
}
```
```js
//Add a vendor prefix for -webkit-
code
    .get({
        type: 'Declaration',
        name: 'border-radius'
    })
    .cloneBefore() //clone the declaration
    .setVendor('webkit');

console.log(code.toString());
/*
div {
    -webkit-border-radius: 1px;
    border-radius: 1px;
}
*/
```

### .setNameWithVendor()

Change the name and vendor prefix of the element. It's a shortcut for change the name and vendor. Available only for some elements.

```css
body {
    border-top-right-radius: 1px;
}
```

```js
//Add a vendor prefix for -moz-
code
    .get({
        type: 'Declaration',
        name: 'border-radius'
    })
    .cloneBefore() //clone the declaration
    .setNameWithVendor('-moz-border-radius-topright');

console.log(code.toString());
/*
div {
    -moz-border-radius-topright: 1px;
    border-radius: 1px;
}
*/
```
