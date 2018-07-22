Note the difference between = and ==. One thing I really don't like about this video is that he shows a very bad programming practice. You will often find yourself comparing a constant value, e.g. a number like 10 or a string like "hello" to a variable. When you do that ALWAYS put the constant on the left, and the variable on the right. e.g. Never do:
if (x = 10) { \\BAD, WRONG!
instead, do:
if (10 = x) { \\better!
because in the first line, you changed x to the value of 10 when you intended to compaire it to 10. (can you see why? stop until you see it. Ask if you don't) And the compiler won't error out on that code, it will just do what you told it to do. The second line will generate an error, and help you catch your mistake. What you really wanted to do is:
if (10 == x) { \\There it is!

Data types
Box
Int 
byte: number 1-256
Floating point numbers
Strings

ASCII: American Standard Code for Information Interchange, a character encoding standard for electronic communication.

Function = variable, technically
Function: list of numbers that can be interpreted as instructions

Everything in a computer is a number. 
We arbitrarily assign letters and operations to numbers. 

Scope, information hiding: 
Function A, uses a variable c. As long as it does its job, it's fine. 
Function B, uses a variable c. As long as it does its job, it's fine. 
Variable c is in the scope of function A. 
Variable c is in the scope of function B. 
This is scope. 
(Example of this would be socks boxes.)

Classes: Description of a physical or real object. 
Ex. classes of rocks, humans, cars, etc. each has its own descriptions, details. 
Method: a function inside of a class. (Ex. start.motor for cars)

Class is just the description that we make of the thing, it isn't actually the real thing. The object is the simulation of the actual thing. 

When we make an object from a class, we call it instantiating. 

Let: cannot be changed. 
Var: can be changed. 

UIkit: library of classes that you can use in Xcode. 
Xcode right column: properties of class, shown in a visual way. 


