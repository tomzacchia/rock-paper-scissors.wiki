I started this project by working on a rough draft of a flow diagram. I wanted to add animations to the application to make it more visually appealing, as such I already had an idea that the JS portion of the project could get quite lengthy. To avoid having one huge file and possibly any conflicts within the same namespace, I decided to implement the MVC pattern and use immediate-invoked-function-expressions (IIFE) to create modules.

<img src="https://github.com/tomzacchia/rock-paper-scissors/blob/master/design/flow-diagram.png" alt="flow-diagram" width="60%" height="60%" />

Although the flow diagram was just a rough draft, it gave me a better idea as to how I was going to structure code and which methods would be needed by each module, which greatly sped up development.

## Modules
I used IIFEs to create the 3 controllers shown in the flow diagram. IIFEs allow us to protect variables and methods in a private scope and return an object literal as an interface for interacting with its public variables and/methods. I also chose to use the reveal pattern in which certain methods are returned in the object literal to make use of ES6 syntax, specifically to avoid writing the following
```js
  // Old syntax
  { method1: method1}

  // ES6 
  { method1 }
```. 
In modules where there were many methods, I found that this made code easier to read [example](https://github.com/tomzacchia/rock-paper-scissors/blob/master/src/js/game-controller.js).

Another reason for the use of modules was to separate concerns. Any data flow between the Game and UI modules is orchestrated by the App module. In this manner it also makes it easier to debug since each module has unique responsibilities, i.e I only need to investigate the UI module for any animation bugs.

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