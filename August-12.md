# Part 1

Document Object Model: DOM
DOM is like a branching graph that shows what is nested under what. 

#header ID
.header class
header tag

Characters>Tokens>Nodes>DOM

HTML is received
HTML tags are converted to tokens
tokens are converted to Nodes
Nodes are converted to the DOM
Tokenization: takes one character at a time and builds up tokens
The tokens are: 
DOCTYPE
start tag
end tag
comment
character
end-of-file

The DOM is not:

part of the JavaScript language
The DOM is:

constructed from the browser
is globally accessible by JavaScript code using the document object

getElementById()
Note: returns a single item
Note: is called on the document object. Ex. document.getElementById()

.getElementsByClassName()
.getElementsByTagName()
Note: .getElementsByClassName() and .getElementsByTagName() =/= .getElementByClassName() and.getElementByTagName() !

Node = class
Interface/blueprint with the properties and methods
node = object
Actual things that are to make up your project

Interface =/= User interface

EventTarget>Node>Element

$0: refers to a highlighted element

id property is on the Element interface. 

The Element Interface inherits all the properties and methods of the Node Interface. 

Query selector method: finds and returns the thing
.querySelector()
Note: this method only returns one element, the first one it finds. 

querySelectorAll method: finds and returns a list of all things that count
.querySelectorAll

# Part 2

Must apply fill/stroke style before the drawing part, or else it isn't applied.

R, G, B, solid

Image data: 
Width, height, data(Uint8ClampedArray)

createImageData
getImageData
