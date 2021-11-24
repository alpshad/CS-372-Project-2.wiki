# Conditionals in SIMPLE
Conditionals in SIMPLE take the form of `If <boolean expression> Then ... End`. You can also add nested If statements as well as Else and Else If statements if you prefer.

## Examples
Here is an example of a non-nested conditional without an Else clause:
```
x = 10
If x == 10 Then
    Say "x is 10"
End
```
Here is an example of a non-nested conditional with an Else clause:
```
x = 10
If x == 20 Then
   Say "x is 20"
Else
   Say "x is not 20"
End
```
Here is an example of a non-nested conditional with an Else If clause:
```
x = 10
If x == 20 Then
   Say "x is 20"
Else If x == 10 Then
   Say "x is 10"
Else
   Say "x is not 10 or 20"
End
```
Here is an example of a nested conditional:
```
x = 10
If x % 2 == 0 Then
   If x == 10 Then
      Say "x is 10
   End
End
```