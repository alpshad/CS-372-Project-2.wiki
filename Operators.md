# Operators in SIMPLE
SIMPLE supports boolean operators, as well as comparison and mathematical operators.

## Supported Operators
```
And
Or
Not
Xor
< (Less than)
> (Greater than)
<= (Less than or equal to)
>= (Greater than or equal to)
== (Equal to)
+ (Addition)
- (Subtraction)
* (Multiplication)
/ (Division)
% (Modulus)
^ (Exponentiation)
```
SIMPLE follows standard order of operations when it comes to math operators. And/Or/Not/Xor come before comparisons, which come before math operators. Note that SIMPLE only supports integer division.

## Examples
Some examples of using operators:
```
x = 10
y = 2
z = True
a = False
z And a                 // False
z Or a                  // True
z Xor a                 // True
Not z                   // False
x < y                   // False
x > y                   // True
x <= y                  // False
x >= y                  // True
x == y                  // False
x + y                   // 12
x - y                   // 8
x * y                   // 20
x / y                   // 5
x % y                   // 0
x ^ y                   // 100
```