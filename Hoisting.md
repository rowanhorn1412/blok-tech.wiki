# Hoisting
JavaScript works with the JavaScript engine. When the browser runs your website, the compiler reads and runs the written code. This part of the runtime has two phases: 

1. The Creation Phase 
2. The Execution Phase. 

During the creation phase is the point where hoisting comes up.

During the Execution phase the code is ran.

### What does Hoisting
In the creation phase the declarations will be moved up to the top of their scope. When the declaration is global scoped, it will move up to the top of your document (in the memory). When it has a local scope, for example in a function, it will be moved up to the top of the function(in the memory). The declaration will be saved, without the assignment. This will stay in the same place in your code.

### What happens under water?
With the example below here, you would expect to have an ReferenceError, with the text 'message is not defined'

```javascript


var bar = 'bar';
console.log(bar);
```

this is what the code will look like when the Interpreter did his first run.

```javascript

var bar;
console.log(bar); 
var bar = 'bar';
```
### Functions
Hoisting isn't only for var declaration. Also function declaration will be moved up to the top of their scope with hoisting. The function declaration will be moved up to the top, above all the variable declaration.

### Sources
* MDN. (2020, March 27). Hoisting. Retrieved may 16, 2021, from https://developer.mozilla.org/en-US/docs/Glossary/Hoisting

* Garcia, T. R. (2018, September 4). A brief review of Scoping and Hoisting in JavaScript. Retrieved May 16, 2021, from https://www.freecodecamp.org/news/a-brief-review-of-scoping-and-hoisting-in-javascript-e74c38283b65/