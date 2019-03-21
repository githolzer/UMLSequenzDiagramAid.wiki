# Syntax
Here's the syntax you must use to create sequence-diagrams.  
Every string may contain | (vertical bars) for line breaks inside e.g. a long call-message.

## Structur
Every source starts with `objects:` followed by a list of object names and classes.
```
start = "objects:", object, {",", object}
object = name,[":", class] | _name, ":", class 
class = (* a string *)
name = (* a string *)
```

## Actor
Before the first call a switch determins if a stick-figure, a clock, or nothing apears.
```
switch = "actor" | "clock" | "none"
```

## Calls
A call is an object name followed by a . (dot). After the dot a message-string follows, which may be empty.  
For constructor-calls a `new` is pre-set, and for destructor calls use `destroy()`
```
call = ["new "], name, ".", text | "destroy()"
```
Every call has to end with a return.
```
return = "return", [return-value] | "r", [return-value]
return-value = (* a string *)
```
## Box (Frame)
A frame starts with `box`, followed by a type and optionally endes by a text:  
`box = "box", text, [text]`

A box ends with `end` and may contain `else = "else", [text]` inbetween.

## Extra vertical space
An extra vertical space can be added anywhere with `ygap`.


