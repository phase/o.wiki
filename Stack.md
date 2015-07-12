#The Stack
You can push & pop things from the stack, as well as manipulate the items on it,

##Pushing

###Strings
To push a string, you use quote marks.

```
"Hello, World!"
```

###Numbers
Numbers are written in base 36, from 0 to Z. This pushes `2`, `3`, and `36`.

```
23Z
```

###Together, now
```
"Hello, World!"2345
```

Stack contents:
* 5
* 4
* 3
* 2
* Hello, World!

##Popping
`;` is used to pop the top value off the stack.

```
23;4
```

Stack contents:

* 4
* 2

##Stack Manipulation

* `.` clones the top of the stack
* `\` swaps the top to values on the stack
* `@` moves the third value on the stack to the top
* `r` reverses the stack
* `l` pushes the length of the stack to the stack
* `o` pops the top value and prints it