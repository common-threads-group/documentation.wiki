### Ember JS
* [Coding Style](https://github.com/DockYard/styleguides/blob/master/engineering/ember.md)
* [Best Practice](https://medium.com/@jordanvincent/ember-actions-best-practices-442be5eed88d) *Blog Post*

General Tip, do **NOT** directly manipulate the DOM. 

### Node JS
* [NodeJS Style Guide](https://github.com/felixge/node-style-guide)

### JavaScript
* [JS Style Guide](https://github.com/airbnb/javascript)
* Comments:
    * Comment a line if it is tricky
    * Put a comment at the top of each function similar to:
``` js
/**
 * This function takes a parameter and adds 1 to it
 * 
 * @param {number} x : the number to have 1 added to it
 * @returns : 1 plus the argument
 */
function foo (x) {
    return x + 1;
}
```
```
    * Put a comment at the top of Classes or modules similar to:
```
``` js
/**
 * @class Bar: This class handles xyz
 */
class Bar {
    baz() {

    }
}
```
