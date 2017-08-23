# Modular Pattern
* Provides loose coupling and support well-structured code.
* In terms of OOPS- Modules are classes
* One of the many advantages of classes is encapsulation - protecting states and behaviors from being accessed from other classes. The module pattern allows for public and private access levels.

```
//in javascript
var a = 1;
a.toString(); //string representation of a - '1'
but
1.toString(); //syntax error as 1 is value
(1).toString(); //1 is now evalutated first, the run toString() method

//similarly
function() {alert('something');}() //not working as function is not evalutaed

(function() {alert('something');})() //working fine as function first evaluated and then executed

(function(name) {alert(name);})('ranjan')
```


# Module Pattern
* It also keeps things very simple and easy to read and use.
* Uses Objects in a very nice way, and doesn’t bloat your code with repetitive this and prototype declarations.

### Creating a module
* It uses IIFE (Immediately Invoked Function Expression)in which function create new scope
* we need to namespace our code so that we can access any methods we return.
```
var Module = (function () {
  // code
})();
```
* doesn’t strictly have private methods, but we can create a working equivalent.

### Private Method
```
var Module = (function() {
  var privateMethod = function() {

  }
})();
```

### Understanding return
* Modules will use return and return an Object
* Method that bound to module can be accessed using Module namespace
```
var Module = (function() {
  //code
  return {
    publicMethod: function() {

    }
  }
})();

//we can call public method as
Module.publicMethod();
```
```
var Module = (function() {
  var privateMethod = function() {}
  return {
    publicMethod1: function() {},
    publicMethod2: function() {},
    publicMethod3: function() {}
  }
})();
```

### Locally scoped object literal
```
var Module = (function() {
  //locally scoped object 
  var myObject = {};

  //declared with var, private method
  var someMethod1 = function() {}

  //declared with locally scoped object
  myObject.someMethod2 = function() {}

  return myObject;
})();
```

### Stacked locally scoped object literal
```
var Module = (function() {
  var privateMethod = function() {}

  var MyObject = {
    publicMehtod1: function() {},
    publicMethod2: function() {}
  }

  return MyObject;
})();
```

### Revealing Module Pattern
* One of neat variant
```
var Module = (function() {
  var privateMethod = function() {};
  
  var someMethod = function() {};

  var anotherMethod = function() {};

  return {
    someMethod: someMethod,
    anotherMehtod: anotherMethod
  }
})();
```

### Extending Module
* Suppose we have a module name -> Module, and want to create a new module ModuleNew and add some function to the existing module
```
//Module
var Module = (function() {
  var privateFunction = function() {}

  var someFunction = function() {}

  var anotherFunction = function() {}

  return {
    someFunction: someFunction,
    anotherFunction: anotherFunction
  }
})();

var ModuleNew = (function(Module) {
  Module.newFunction = function() {}
  return Module;
})(Module || {});
```

### Private Naming convention
```
var Module = (function() {
  var _privateMethod = function() {}

  var publicMethod = function() {
    _privateMethod();
  }
  return {
    publicMethod: publicMethod
  }
})();
```