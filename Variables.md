**Variables** hold one value that can be pushed to the stack. To make a variable, you use `:`. This will pop the top of the stack and set the variable's value to the popped value.

```
4:C
```

`C` is not set to `4`. This will override any numbers, so using `C` won't push `12` anymore, it will push `4`. You can use any Unicode characters, but they will add to you [byte count](https://mothereff.in/byte-counter).

To push the value of a variable, you just have to use it as an operator.

```
4:k kk+
```

The stack now holds `8`:

* `4` is pushed
* the value of `k` is set to `4`, popping it off the stack
* `k` is pushed twice, putting two `4`s on the stack
* the two `4`s are added together, leaving `8`

To change the value of a variable, you just have to reassign it to the top of the stack using `:`.

```
4:l 5:l ll*
```

The top of the stack is now `25`.