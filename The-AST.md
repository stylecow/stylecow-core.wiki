## The parser

The stylecow parser converts a string with css code in an [abstract syntax tree (AST)](https://en.wikipedia.org/wiki/Abstract_syntax_tree). Each css element (a rule, a declaration, a value, a selector, etc) is an object with other parent and children elements. Let's take, for example, the following code:

```css
html, body.home {
    font-family: Arial, Helvetica;
    color: black;
    margin: 10px 20px;
}
```

The AST representation is something like:

```
[Root]
  [Rule]
     [Selectors]
        [Selector]
            [TypeSelector name="html"]

        [Selector]
            [TypeSelector name="body"]
            [ClassSelector name=".home"]

     [Block]
        [Declaration name="font-family"]
            [Value]
                [Keyword name="Arial"]
            [Value]
                [Keyword name="Helvetica"]

        [Declaration name="color"]
            [Value]
                [Keyword name="black"]

        [Declaration name="margin"]
            [Value]
                [Unit name="px"]
                    [Number name="10"]

                [Unit name="px"]
                    [Number name="20"]
```

Some objects created by the stylecow parser use the `Array.prototype` as their basis, so you can iterate with the objects in the following way:

```js
var stylecow = require('stylecow');

var code = stylecow.parseFile(input);

console.log(code.type);                // Root
console.log(code[0].type);             // Rule
console.log(code[0][0].type);          // Selectors
console.log(code[0][0][0].type);       // Selector
console.log(code[0][1].type);          // Block
console.log(code[0][1][0].type);       // Declaration
console.log(code[0][1][0].name);       // font-family
console.log(code[0][1][0][0].type);    // Value
console.log(code[0][1][0][0][0].type); // Keyword
console.log(code[0][1][0][0][0].name); // Arial

// you can use all Array.prototype methods
// to iterate with the code (forEach, some, every, filter, etc)

//Iterate through all childrens of the root
code.forEach(function (child) {
    console.log(child.type);
});
```

All objects can be converted to css code easily, using the method `.toString()`

```js
//Stringify the code
console.log(code.toString());

/*
html, body {
    font-family: Arial, Helvetica;
    color: black;
    margin: 10px 20px;
}
*/

//Stringify just some part of the code:
var declaration = code.get('Declaration');

console.log(declaration.toString());
// font-family: Arial, Helvetica;

//toString() is called automatically on use the object as a string:

console.log('Declaration -> ' + declaration);
// Declaration -> font-family: Arial, Helvetica;
```
## Types of elements

There are several types of objects available. Some of these objects are array-like (use `Array.prototype` and can contain children) and some have a `name` property. In the future, the number of objects can increase for more specify, but for now, the available types are:

type | description | array-like | .name
-----|-------------|----------|------
AttributeSelector | Stores an attribute selector, for example `[href$="http://"]` | yes | no
AtRule | Stores an at-rule. For example `@import`, `@media`, etc. | yes | Returns the rule name (omiting "@").
Bang | Stores a "bang" keyword, for example `!important`. | no | Returns the bang name (omiting "!")
Block | Used to store the content of a rule or at-rule | yes | no
ClassSelector | Stores a class selector, for example `.active`. | no | Returns the class name (without dot).
Combinator | The combinator of a selector, for example `+`, `~`, `&gt;`, etc. | no | Returns the combinator name.
Comment | Contains a css comment. | no | Returns the content
ConditionalExpression | Contains an expression of a conditional selector or media-query. For example `(min-width: 30px)` | yes | no
ConditionalFeature | Contains the feature of a conditional selector or media-query. For example `min-width: 30px`| yes | Returns the feature name
ConditionalSelector | Contains a selector for a conditional at-rule. Used, for example in `@supports` | yes | no
Declaration | To store a css declaration. | yes | Returns the declaration name.
Expression | To store any math expression stored between parenthesis, for example `(3 + 5)`. It's used in `calc()` functions. | yes | no
ExtensionName | Stores a extension name, used for variables, custom media, etc. For example `--main-color`. | no | Returns its name (without dashes).
Function | Contains a css function, for example `rgba()` | yes | Returns the function name.
Hex | Stores a hex value, for example `#CCC`. | no | Returns the name (without #).
IdSelector | Stores an id selector, for example `#menu`. | no | Returns the id name (without #).
Keyword | Used to store non quoted values, for example `inherit`. | no | Returns its name.
MatchCombinator | Stores the match combinator of an attribute selector. It is the `$=` of `[href$="http://"]`. | no | Returns its name.
MediaQueries | Used to store a media query list. | yes | no
MediaQuery | Used to store each individual media query. | yes | no
Number | Stores a number. | no | Returns the number.
Operator | Stores a math operator, for example `+`, `/`, etc. | no | Returns its name.
PlaceholderSelector | Stores a placeholder selector, for example `%my-style` | no | Returns its name
PseudoClass | Stores a pseudoclass selector, for example `:hover` or `:nth-child(odd)`. | deppends | Returns the pseudoclass name (without colon).
PseudoElement | Stores a pseudoelement selector, for example `::before`. | no | Returns the pseudoelement name (without double colon).
Ratio | Stores an aspect ratio, for example `16/9`.  | yes | no
Root | Object that content the whole css code | yes | no
Rule | Represents a css rule. | yes | no
Selector | Represents a css selector. | yes | no
Selectors | Represents a selector list. | yes | no
String | Represents a string. | no | Returns the string (without quotes)
TypeSelector | Stores a type selector, for example `body`. | no | Returns the type name.
UniversalSelector | Represents an universal selector (`*`). | no | no
Unit | Stores a css unit, for example `px`, `em`, `%`, etc. | yes | Returns the unit name
Value | Represents a value of a declaration or an argument of a function. | yes | no