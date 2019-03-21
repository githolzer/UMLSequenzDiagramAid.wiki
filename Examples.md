# Examples
# Sending messages
In the following example `theGui`-Object receives the `insert`-message. This calls while processing `theControl.process`, which returns `ok`.
```
objects: theGui:Gui, theControl:Control   
theGui.insert("first", "last")  
	theControl.process("first", "last") 
	r ok
r
```
