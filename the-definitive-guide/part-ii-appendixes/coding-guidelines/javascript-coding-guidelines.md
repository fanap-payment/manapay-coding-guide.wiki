# JavaScript Coding Guidelines
This guideline explains mostly how we want JavaScript code to be formatted; and it does not deal with the User Interface structure.

## Naming Conventions
* Files have to be encoded in UTF-8 without byte order mark (BOM).

## Doc Comments
Generally, doc comments follow the following form:

```js
/**
 *
 */
```
Generally, we do not use @api annotations, as private methods and attributes are marked with @‌private and prefixed with an underscore. So, everything which is not marked as private belongs to the public API!


## Code Style
* Use single quotes(‘) instead of double quotes(”) for string quoting
* Use a single var statement at the top of a method to declare all variables:

```js
function() {
        var myVariable1, myVariable2, someText;
        // now, use myVariable1, ....
}

Please do **not assign** values to the variables in the initialization, except empty
default values::

// DO:
function() {
        var myVariable1, myVariable2;
        ...
}
// DO:
function() {
        var myVariable1 = {}, myVariable2 = [], myVariable3;
        ...
}
// DON'T
function() {
        var variable1 = 'Hello',
                variable2 = variable1 + ' World';
        ...
}
```