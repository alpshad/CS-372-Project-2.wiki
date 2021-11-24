# Types of Loops
SIMPLE supports both While loops and ranged For loops. 

## While Loops
While loops in SIMPLE are denoted with the syntax `While <boolean expression> Do ... End`. How do they work? Well, the boolean expression is checked, and if it is true, the code inside the loop is executed. This process continues until the boolean expression evaluates to false.

### Examples
An example of a properly-terminating While loop:
```
x = 1
While x < 10 Do
    Say x
    x = x + 1
End
```
This will print out every value of x from 1 to 10, exclusive. 

Be careful when writing While loops because they do not inherently increment. That means infinite (non-terminating) loops can occur if you do not manually update the variables in the boolean expression:
```
While x < 10 Do
    Say x
End
```
This will print out ```1``` infinitely since the value of x is never changed.

## For Loops
For loops in SIMPLE are denoted with the syntax ```For <var> = <num> To <num> Do ... End```. They iterate the number of times specified by the range given in the declaration.
### Examples
An example of a properly-terminating For loop:
```
For x = 1 To 10 Do
    Say x
End
```
This will print out every x from 1 to 10, inclusive, and will automatically increment the counter variable (in this case `x`) by one each time. This avoids infinite loops.