### What is Context?
Context is related to objects. It refers to the object to which a function belongs. When you use the JavaScript “this” keyword, it refers to the object to which function belongs or piece of code which is being executed at the moment.

There are 2 fases
* Creation Phase
* Execution Phase

### The creating phase
The JavaScript compiler will run the code multiple times, right before it goes on to the executing phase. In the creation phase the compiler will take all the declarations, and store them in the memory without their specific value. They have an assigned value of undefined. After the first run is done, and the compiler has all the declarations hoisted. The ``` this ``` keyword is created, and stored in the memory. 


### The Execution phase
In this phase assignments to all those variables are done and the code is finally executed.

```javascript
let person = {
  firstName: "Mark",
  lastName : "Wittenbergen",
  id       : 1234,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

and this will be the outcome of the function
``` 
Mark Wittenbergen
```


### Sources

Arora, S. (n.d.). Understanding Execution Context and Execution Stack in Javascript. Retrieved June 26, 2020, from https://blog.bitsrc.io/understanding-execution-context-and-execution-stack-in-javascript-1c9ea8642dd0

* Chisholm, K. (March 6, 2020) What is the Difference Between Scope and Context in JavaScript?. Retrieved June 26, 2020, from
https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/

* Gupta, D. (Jan 6, 2019) Understanding Javascript ‘this’ keyword (Context). Retrieved June 26, 2020, from https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786



