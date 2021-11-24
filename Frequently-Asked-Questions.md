# Loops
* Does SIMPLE support Foreach loops?
<br>A: Not at the present moment, no. Either use a For loop or a While loop instead.
* Can I use nested loops? A For loop inside a While loop, for example?
<br>A: Yes! Just write a new loop entirely inside the outer loop, and don't forget to add the `End` tags.

# Data Types
* Does SIMPLE support arrays?
<br>A: No, aggregate data types such as arrays are not yet supported by the language.
* Does SIMPLE support real numbers?
<br>A: No, SIMPLE supports only NUMERIC type values, which are the equivalent of Java `int`s.
* What does SIMPLE support, then?
<br>A: SIMPLE fully supports STRING, NUMERIC, and BOOLEAN type values.
* But what if I want arrays and real numbers?
<br>A: Too bad.

# Usage
* Why did you decide to make SIMPLE?
<br>A: It was for a class project. As for the design of the language itself, we decided that we wanted to make a language that had extremely SIMPLE syntax (ba dum bah) that anyone could pick up, especially as a first programming language since it isn't that complex.
* How does SIMPLE work?
<br>A: SIMPLE works by sequentially interpreting the lines of your program. It uses RegEx and Java code to translate your coded into output that you see on the screen!