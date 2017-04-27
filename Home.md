Object Oriented Style Javascript Programming

Everything in javascript is an object, it's either a direct or indirect child of window object. That means if a function named functionA is declared, then there is an object created window.functionA while the fully qualified name is actual .window.functionA

![](https://github.com/bigdata4net/bigdata4net.github.io/blob/master/images/functionA.JPG?raw=true)

Look into how the functionA looks like:
![](https://github.com/bigdata4net/bigdata4net.github.io/blob/master/images/functionAinScope.JPG?raw=true)

from the graph, it's seen that functionA has a list of properties(keys) by default:
arguments:null,
caller:null,
length:0,
name:"functionA",
prototype:object
__proto__:function()

so what is prototype
It's the foundation of the OOP style programming. The prototype field keeps the definition of the super object. The accessibility of the window.functionA is:

functionA -> functionA.prototype ->functionA.prototype.prototype -->functionA.prototype. ... .prototype (until it's null)


then what does prototype:object means?
It means functionA is subclass of object. This also explained why function is also a object.

then what is __proto__:function ?
__proto__ is a reference to the object's definition, which is a function. 








