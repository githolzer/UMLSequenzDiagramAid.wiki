# Sequence Diagram Aid
This sequence diagram generator was coded by Roland Holzer and is only capable of those UML parts needed in the gymnasium (high school).

## general structure
The first line must start with *objects:* followed by a comma-seperated list of objects used in this diagram.<br>
An object has the syntax *name[:class]* i.e. the object name optionally followed a colon and a class name or *_name:class* as an anonymous object.<br>
Object-names with a _ at the beginning are not displayed they are only for referencing the object in calls.<br>
Object names with *[ ]* at the end are displayed as multi-objects. The brackets are part of the name.<br>
A ygap adds extra vertical space.<br>
A newline can be entered by | (vertical bar) in any String.<br>

## switches
* *none* - no actor or timer just a synchron call at the start
* *actor* - an actor at the start (asynchron call)
* *clock* - a timer at the start (asynchron call)

## calls
Calls are lines with *object-name.method(...)*. No checks are made the call starts at the current active object and is given to the object in the call.<br>
A call can start with *new* which creates a constructor-call. It will only adjust the y-coordinate of the lifeline.<br>
A call ends with *return [value]*. Instead of return a simple *r* can be used.<br>
A *destroy()* is a destructor-call. This will end the life-line.<br>

## boxes
A box surrounds every call made between *box name [condition]* and *end*.<br>
An empty box surrounds the current object and has a width so that the name and condition fits inside.<br>
With *else [condition]* alternatives can be placed in an *alt box* (or any other box if it makes sense to you).<br>

## examples
see [here](https://github.com/githolzer/UMLSequenzDiagramAid/wiki/examples)