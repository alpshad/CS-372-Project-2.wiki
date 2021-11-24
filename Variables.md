# Variables in SIMPLE
### Assignment
Variables are assigned with `=`, as in the following example:
```
x = 10
y = "Hi"
z = True
```
Variables can be assigned to values or expressions, and are evaluated by the translator before being stored. 

Available types are `Strings`, `Booleans`, and `Numbers`. 
* `Strings` are anything surrounded by double quotes (`""`).
* 'Booleans' are anything evaluating to `True` or `False`, including the values `True` and `False` themselves.
* `Numbers` are anything evaluating to a discrete integer, such as `1`, or `999`.

Types are not declared by the programmer, but are rather inferred by the given value by the translator.
For examples, `x = 10` infers `x` to be of `NUMERIC` type, `x = "Hi"` infers `x` to be of `STRING` type, and `x = True` infers `x` to be of `BOOLEAN` type.

### Static or Dynamic?
SIMPLE uses dynamic typing. That means that the types of variables can change throughout the run of your program. For example, something like
```
x = 20
Say x
x = "Hi"
```
is perfectly valid.