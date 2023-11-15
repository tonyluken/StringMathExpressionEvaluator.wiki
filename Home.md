Welcome to the stringMathExpressionEvaluator wiki!

StringMathExpressionEvaluator evaluates all math expressions using Java's double precision arithmetic.

## Numbers
Number strings are represented as a series of decimal digits (with or without a decimal point). Scientific notation is also supported using the standard E notation. All numbers can be preceded by an optional sign. Some examples of valid number strings are:

| Number String | Floating point value |
| :---: | :---: |
| "2" | 2.0 |
| "2.3" | 2.3 |
| "+2" | 2.0 |
| "-2.3" | -2.3 |
| ".3" | 0.3 |
| "-.3" | -0.3 |
| "2.99792458e8" | 2.99792458x10<sup>8</sup> |
| "2.99792458e+08" | 2.99792458x10<sup>8</sup> |
| "+2.99792458e+008" | 2.99792458x10<sup>8</sup> |
| "1.38065e-23" | 1.38065x10<sup>-23</sup> |

## Operators
The table below lists the available operators and is ordered from highest to lowest precedence:

| <span> | <span> | <span> | <span> | <span> |
| --- | --- | --- | --- | --- |
| ( | ) |    |    | parentheses |
| + | - |    |    | unary sign |
| ^ |   |   |    | exponentiation |
| * | / | % |    | multiplication, division, modulus |
| + | - |    |    | addition, subtraction
| > | >= | < | <= | greater than, greater than or equal, less than, less than or equal |
| == | != |    |    | equality, non-equality |

Operators at the same level of precedence are evaluated left to right within the expression with the exception of the exponentiation operator. In other words, "7\*4/2%3" is equivalent to "((7\*4)/2)%3" but "1.2^1.3^1.4^1.5" is equivalent to "1.2^(1.3^(1.4^1.5))".

Also note that unlike standard Java, the relational operators return a floating point type rather than a boolean type. They return floating point 1.0 if the relation is true and 0.0 if the relation is false. This is similar to their behavior in C or C++ where the floating point value of 0.0 is treated as false and any non-zero value is treated as true.

## Functions
The table below lists the available functions (those in **bold** are exactly equivalent to their namesake in <a href="https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html">java.lang.Math</a>):

| Function | Description |
| :------- | :---------- |
| pi() | The ratio of a circle's circumference to its diameter, see [java.lang.Math.PI](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#PI) |
| e() | The base of the natural logarithms, see [java.lang.Math.E](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#E) |
| **abs(x)** | Returns the absolute value of x, see [java.lang.Math.abs](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#abs-double-) |
| **ceil(x)** | Returns x rounded up to the nearest integer, see [java.lang.Math.ceil](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#ceil-double-) |
| **floor(x)** | Returns x rounded down to the nearest integer, see [java.lang.Math.floor](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#floor-double-) |
| **round(x)** | Returns x rounded to the nearest integer, see [java.lang.Math.round](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#round-double-) |
| **signum(x)** | Returns -1.0 if x is less than zero, +1.0 if x is greater than zero, or 0.0 is x is equal to zero, see [java.lang.Math.signum](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#signum-double-) |
| **sqrt(x)** | Returns the square root of x, see [java.lang.Math.sqrt](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#sqrt-double-) |
| **cbrt(x)** | Returns the cube root of x, see [java.lang.Math.cbrt](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#cbrt-double-) |
| **sin(x)** | Returns the sine of x, see [java.lang.Math.sin](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#sin-double-) |
| **cos(x)** | Returns the cosine of x, see [java.lang.Math.cos](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#cos-double-) |
| **tan(x)** | Returns the tangent of x, see [java.lang.Math.tan](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#tan-double-) |
| **asin(x)** | Returns the arcsine of x, see [java.lang.Math.asin](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#asin-double-) |
| **acos(x)** | Returns the arccosine of x, see [java.lang.Math.acos](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#acos-double-) |
| **atan(x)** | Returns the arctangent of x, see [java.lang.Math.atan](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#atan-double-) |
| **sinh(x)** | Returns the hyperbolic sine of x, see [java.lang.Math.sinh](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#sinh-double-) |
| **cosh(x)** | Returns the hyperbolic cosine of x, see [java.lang.Math.cosh](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#cosh-double-) |
| **tanh(x)** | Returns the hyperbolic tangent of x, see [java.lang.Math.tanh](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#tanh-double-) |
| asinh(x) | Returns the hyperbolic arcsine of x |
| acosh(x) | Returns the hyperbolic arccosine of x |
| atanh(x) | Returns the hyperbolic arctangent of x |
| **exp(x)** | Returns e raised to the power of x, see [java.lang.Math.exp](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#exp-double-) |
| **log(x)** | Returns the natural logarithm of x, see [java.lang.Math.log](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#log-double-) |
| log2(x) | Returns the base 2 logarithm of x |
| **log10(x)** | Returns the base 10 logarithm of x, see [java.lang.Math.log10](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#log10-double-) |
| **toradians(x)** | Returns x degrees converted to radians, see [java.lang.Math.toRadians](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#toRadians-double-) |
| **todegrees(x)** | Returns x radians converted to degrees, see [java.lang.Math.toDegrees](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#toDegrees-double-) |
| not(x) | Returns 0.0 if x is non-zero otherwise returns 1.0 |
| fact(x) | Returns the factorial of x, that is x! |
| atan(y, x) | Returns the four-quadrant arctangent, see [java.lang.Math.atan2](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#atan2-double-double-) |
| **atan2(y, x)** | Returns the four-quadrant arctangent, see [java.lang.Math.atan2](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#atan2-double-double-) |
| **hypot(x, y)** | Returns sqrt(x^2 + y^2), see [java.lang.Math.hypot](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#hypot-double-double-) |
| log(b, x) | Returns the base b logarithm of x |
| **max(x, y)** | Returns the more positive of x and y, see [java.lang.Math.max](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#max-double-double-) |
| **min(x, y)** | Returns the more negative of x and y, see [java.lang.Math.min](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#min-double-double-double-) |
| **pow(x, y)** | Returns x to the power of y (same as x^y), see [java.lang.Math.pow](https://docs.oracle.com/javase/8/docs/api/java/lang/Math.html#pow-double-double-)|
| and(x, y) | Returns 1.0 (true) if x and y are both non-zero (true), otherwise returns 0.0 (false) |
| or(x, y) | Returns 1.0 (true) if either x or y or both are non-zero (true), otherwise returns 0.0 (false) |
| xor(x, y) | Returns 1.0 (true) if either x or y but not both are non-zero (true), otherwise returns 0.0 (false) |
| comb(m, n) | Number of combinations of m items taken n at a time |
| perm(m , n) | Number of permutations of m items taken n at a time |
| if(a, b, c) | Returns b if a is non-zero (true), otherwise c is returned |


