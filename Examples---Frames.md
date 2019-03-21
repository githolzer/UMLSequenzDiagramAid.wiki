# Frames
With `box`and `end` a set of calls can be grouped together by a frame. The `box`has to follow a type of the box. After this an optional text e.g. as condition can follow.

## Optional Frames
Optional Frames are created by `box opt <condition>`. Here is an example:  
```
objects: a,b,c 
actor
a.method()
	box opt [x=3]
		b.doSth()
		return
	end
	c.incX()
	return
return
```

![exOpt](https://user-images.githubusercontent.com/48748748/54779590-d13e7180-4c17-11e9-82dd-a564a56ab7ff.png)

## Loops and Break
A `loop-box` may contain a `break`. The `break`may contain calls or may be empty. Here are two examples:
```
objects: a,b[ i ],c 
actor
a.method()
	box loop [i=0 to n]
		b[i].doSth()
		return value
		box break  [value=3]
			c.close()
			r
		end
	end

return
```
![exLoopBreak1](https://user-images.githubusercontent.com/48748748/54779588-d13e7180-4c17-11e9-8e32-d26925c8d979.png)


***
```
objects: a,b[ i ]
actor
a.method()
	box loop [i=0 to n]
		b[i].doSth()
		return value
		box break  [value=3]
			
		end
	end

return
```
![exLoopBreak2](https://user-images.githubusercontent.com/48748748/54779592-d1d70800-4c17-11e9-9e0d-b5c9ac0f6152.png)

## Alternatives 
If you have multible alternatives in a box (e.g. `alt` or `par`) you can use `else <text>` inside a box to get it done:
```
objects: a,b
actor
a.method( )
	b.getValue( )			
	return value
	box alt  [value=3]
		b.doIt()
		r
	else [value = 4]
		b.doMore()
		r
	else
		a.recall()
		r			

	end
	
r
```
will you give this:
![exAlt](https://user-images.githubusercontent.com/48748748/54779591-d13e7180-4c17-11e9-9e29-2bf3edc98374.png)