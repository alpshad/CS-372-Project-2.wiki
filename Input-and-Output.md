## Printing to Standard Output
In any program, you can print to standard output with either the `Say` or `SaySame` commands.

### Say
`Say` prints anything entered as parameters with a new line afterward. Anything separated with commas will be printed on the same line with a space in between.
```
Say "Hi"
Say "Hello", "World"
Hi
Hello World
```
Variables can be printed as well, just put the variable name as an input to the function:
```
x = 10
Say x
10
```

### SaySame
`SaySame` works the same as `Say`, except without putting a new line after anything that gets printed.
```
SaySame "Hi"
SaySame "Hello", "World"
HiHello World
```
It can also print variables in the same way as `Say` does:
```
x = 10
SaySame 10
10
```

## Command Line Arguments
When running any SIMPLE program, you can input any number of command line arguments after the filename. In the code of your program, you can access the number of given arguments with the variable `a#` from anywhere, and each individual argument can be accessed with `a*`, where the `*` is the order of the argument, starting at 1. For example,
<br>Command Line:
```
java Translator commands.txt "Hello World, " "Sherlock Holmes"
```
Code:
```
Say a#
Say a1, a2
```
Output:
```
Hello World, Sherlock Holmes
```