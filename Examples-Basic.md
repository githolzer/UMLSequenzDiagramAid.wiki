# Examples
## Lifelines
Lifelines can be generated with or without classes. Anonymous objects start with an underscore, so you can reference them to send messages. Multi-objects has square brackets after the name or the class.
````
objects:  a:A, _b:B, c, d[ ], e:E[ ]  
```` 
generates the following life-lines: 
1. `a` as an object of the class `A`
1. an object of class `B` the name `_b` is only to send messages 
1. `c` is an object without a given class
1. `d[]` is a multi-object
1. `e` is a multi-object from class `E`


![output](https://user-images.githubusercontent.com/48748748/54767006-9ed34b00-4bfc-11e9-8067-3a50102285d6.png)




## Sending messages
A call starts at the current object. The message is send to the given object by `object.message`.  
In the following example `theGui`-Object receives the `insert`-message. This calls while processing `theControl.process`, which returns `ok`.
```
objects: theGui:Gui, theControl:Control   
theGui.insert("first", "last")  
	theControl.process("first", "last") 
	r ok
r
```
![output](https://raw.githubusercontent.com/githolzer/UMLSequenzDiagramAid/master/img/ex1.png)

## Self-message 
Even if a lifeline is active you can call methods (i.e. send messages). This examples shows the result:
```
objects:  a:A, b:B
a.doIt()
	b.lotsOfWork()
		b.job1()
			b.job2()
			r ans1
		r ans2
		a.quest()
			b.job3()
			r
		r
	r
r
```
![exSelf](https://user-images.githubusercontent.com/48748748/54778874-106bc300-4c16-11e9-8c42-e6e9a3687547.png)

## Actor etc.
You can use a stick-man or a clock for the initial call. Just flip the switch by
* `actor` for the stick-man
* `clock` for the clock
* `none` for neighter nor
Here is an example:
```
objects:  a:A, someone
actor
a.humanLabour()
	someone.dontDoItYourself()
	r
r
none
a.nobody()
r
clock
a.ticktock()
r
```
This code produces the following output:
![exactor](https://user-images.githubusercontent.com/48748748/54768181-f2469880-4bfe-11e9-954c-e7b08bf9218d.png)

## Constructor
For a constructor-call you just place a `new` infront of the call.
```
objects:  a:A, b:B
a.doIt()
	new b.constructor()
	r
r
```
![exConst](https://user-images.githubusercontent.com/48748748/54778506-22009b00-4c15-11e9-8228-db1323c067fa.png)

## Destructor
Call `destroy()` to destruct an object.
```
objects:  a:A, b:B
a.doIt()
	b.destroy()
	r
r
```
![exDestroy](https://user-images.githubusercontent.com/48748748/54778634-7d328d80-4c15-11e9-8108-4ab8087e98e9.png)
