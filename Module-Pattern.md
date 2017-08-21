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
