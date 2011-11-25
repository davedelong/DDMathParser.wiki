DDMathParser recognizes all common mathematical operators:

<table>
<tr>
    <th>Operator</th>
    <th>Function</th>
    <th>Description</th>
</tr>
<tr>
    <th colspan=3 align="center">Standard Operators</th>
</tr>
<tr>
    <td><code>+</code></td>
    <td><code>add</code></td>
    <td>addition and unary positive</td>
</tr>
<tr>
    <td><code>-</code>&nbsp;and&nbsp;<code>&minus;</code></td>
    <td><code>subtract</code>&nbsp;and&nbsp;<code>negate</code></td>
    <td>subtraction and negation</td>
</tr>
<tr>
    <td><code>*</code>&nbsp;and&nbsp;<code>&times;</code></td>
    <td><code>multiply</code></td>
    <td>multiplication</td>
</tr>
<tr>
    <td><code>/</code>&nbsp;and&nbsp;<code>&divide;</code></td>
    <td><code>divide</code></td>
    <td>division</td>
</tr>
<tr>
    <td><code>%</code></td>
    <td><code>mod</code></td>
    <td>modulus</td>
</tr>
<tr>
    <td><code>!</code></td>
    <td><code>factorial</code></td>
    <td>factorial</td>
</tr>
<tr>
    <td><code>**</code></td>
    <td><code>pow</code></td>
    <td>exponentiation</td>
</tr>
<tr>
    <td><code>º</code> or <code>&deg;</code></td>
    <td><code>dtor</code></td>
    <td>converts the value to radians</td>
</tr>
<tr>
    <th colspan=3 align="center">Bitwise Operators</th>
</tr>
<tr>
    <td><code>&</code></td>
    <td><code>and</code></td>
    <td>bitwise and</td>
</tr>
<tr>
    <td><code>|</code></td>
    <td><code>or</code></td>
    <td>bitwise or</td>
</tr>
<tr>
    <td><code>^</code></td>
    <td><code>xor</code></td>
    <td>bitwise xor</td>
</tr>
<tr>
    <td><code>~</code></td>
    <td><code>not</code></td>
    <td>bitwise not</td>
</tr>
<tr>
    <td><code>&lt;&lt;</code></td>
    <td><code>lshift</code></td>
    <td>bitwise left shift</td>
</tr>
<tr>
    <td><code>&gt;&gt;</code></td>
    <td><code>rshift</code></td>
    <td>bitwise right shift</td>
</tr>
<tr>
    <th colspan=3 align="center">Comparison Operators</th>
</tr>
<tr>
    <td><code>==</code>&nbsp;or&nbsp;<code>=</code></td>
    <td><code>l_eq</code></td>
    <td>equal</td>
</tr>
<tr>
    <td><code>!=</code></td>
    <td><code>l_neq</code></td>
    <td>not equal</td>
</tr>
<tr>
    <td><code>&lt;</code></td>
    <td><code>l_lt</code></td>
    <td>less than</td>
</tr>
<tr>
    <td><code>&gt;</code></td>
    <td><code>l_gt</code></td>
    <td>greater than</td>
</tr>
<tr>
    <td><code>&lt;=</code>&nbsp;or&nbsp;<code>&le;</code></td>
    <td><code>l_ltoe</code></td>
    <td>less than or equal</td>
</tr>
<tr>
    <td><code>&gt;=</code>&nbsp;or&nbsp;<code>&ge;</code></td>
    <td><code>l_gtoe</code></td>
    <td>greater than or equal</td>
</tr>
<tr>
    <th colspan=3 align="center">Logical Operators</th>
</tr>
<tr>
    <td><code>&&</code>&nbsp;or&nbsp;<code>&and;</code></td>
    <td><code>l_and</code></td>
    <td>logical and</td>
</tr>
<tr>
    <td><code>||</code>&nbsp;or&nbsp;<code>&or;</code></td>
    <td><code>l_or</code></td>
    <td>logical or</td>
</tr>
<tr>
    <td><code>!</code>&nbsp;or&nbsp;<code>&not;</code></td>
    <td><code>l_not</code></td>
    <td>logical not</td>
</tr>
</table>

## Considerations

### The Degree Operator

The degree operator (<code>&deg;</code>) is interesting.  Because all of the trigonometric functions require their parameters to be passed in radians, the degree operator will convert its operand into radians.  Thus, <code>45&deg;</code> is equivalent to `dtor(45)`.

### Logical Values

The comparison and logical operators both return a boolean value.  During evaluation, that boolean value is strictly interpreted as either `0` (false) or `1` (true).  For example, `@"41 + (1 && 1)"` is literally `41 + true`, but is evaluated as `42`.

On the same note, the operands to the logical operators are also interpreted as booleans (using [`-[NSNumber boolValue]`](http://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/nsnumber_Class/Reference/Reference.html#//apple_ref/doc/uid/20000178-boolValue)).

### Factorial and Logical Not

Differentiating between factorial (`!`) and a logical not (`!`) is difficult.  A `!` is interpreted as a logical not if:

- it is the first token
- it is preceded by a binary operator
- it is preceded by a right associative unary operator

Otherwise it is treated as a factorial.  A `¬` token is always treated as a logical not (for obvious reasons).

### Parentheses and Associativity

For simplification in dealing with [[implicit multiplication]], an opening parenthesis is considered a right associative unary operator, and a closing parenthesis is considered a left associative unary operator.