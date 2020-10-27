I started this project by working on a rough draft of a flow diagram. I wanted to add animations to the application to make it more visually appealing, as such I already had an idea that the JS portion of the project could get quite lengthy. To avoid having one huge file and possibly any conflicts within the same namespace, I decided to implement the MVC pattern and use immediate-invoked-function-expressions (IIFE) to create modules.

<img src="https://github.com/tomzacchia/rock-paper-scissors/blob/master/design/flow-diagram.png" alt="flow-diagram" width="60%" height="60%" />

## Modules

```js
const moduleName = (function() {
  // private variables and/or functions
  
  const function1 = function() { ... }
  return {
    // public properties &  methods
   function1
  }
})(arg1, arg2, etc...)
```