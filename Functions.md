# Intro
Functions in SIMPLE are similar to those of other languages. They act as an aggregate block of code that can take parameters and be used again and again.

## Function Definitions
Functions in SIMPLE are defined by the Func keyword and are bounded by the End keyword. Any code between Func and End belongs to the function and will be run every time the function is called. Function names are required to be camelCase, and parameters are defined after the function name in the following syntax:
```
Func add x, y
    Say x + y
End
```

## Return Values
Functions can also return values to the caller. For example, the add function above with a return statement:
```
Func add x, y
    Return x + y
End
```

## Usage
Functions are called by invoking their name and assigning all parameters. For example, to use the add function above:
```
Say add 1, 2
```
This would print out `3`.