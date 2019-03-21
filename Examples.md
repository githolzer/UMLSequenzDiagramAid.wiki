# Examples
# Sending messages
A call starts at the current object. The message is send to the given object by `object.message`.  
In the following example `theGui`-Object receives the `insert`-message. This calls while processing `theControl.process`, which returns `ok`.
```
objects: theGui:Gui, theControl:Control   
theGui.insert("first", "last")  
	theControl.process("first", "last") 
	r ok
r
```
[[https://github.com/githolzer/UMLSequenzDiagramAid/img/ex1.png|alt=Output of example 1.]]