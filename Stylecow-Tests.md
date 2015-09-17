This class allows to create tests cases using a directory. Each subdirectory is a test case and must have, at least a file called "input.css".

The callback provided to `tests.run()` will be executed for each subdirectory found in the tests directory. This callback receives a testCase instance with the following methods and properties:

* **name** The test name (the name of the folder)
* **css** The ast of the "input.css" file
* **path()** A function to return a path relative to the current test case folder
* **readJson()** Reads and returns a json file
* **writeJson()** Converts an object to json and save to a file
* **read()** Reads a file and returns its content
* **normalize()** Normalize the endlines and trailing newlines of a string
* **write()** Saves a string in a file.
* **assertString()** To tests whether `test.css.toString()` assert with `output.css` file.
* **assertAst()** To tests whether `test.css.toAst()` assert with `ast.json` file.
* **writeString()** To update the `output.css` file with the new css code
* **writeAst()** To update the `ast.json` file with the new ast

Example:

```js
var tests = new stylecow.Tests(__dirname + '/mytests');

tests.run(function (test) {
    console.log(test.name);

    //basic assertions
    test.assertString();
    test.assertAst();
});
```