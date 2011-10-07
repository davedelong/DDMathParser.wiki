The parser recognizes implicit multiplication.  For example, we can write `3(4)` and understand that the answer should be `12`.  Implicit multiplication is applied when a number, variable, or closing parenthesis are followed by either a number, variable, function, or opening parenthesis.

Implicit multiplication is quite simple to recognize.  We only need 2 tokens in order to recognize it:

<table>
<tr>
    <th></th><th></th>
    <th colspan=4 align="center">Current Token</th>
</tr>
<tr>
    <th></th><th></th>
    <th>Number</th>
    <th>Operator</th>
    <th>Variable</th>
    <th>Function</th>
</tr>
<tr>
    <th rowspan=4 valign="middle">Previous<br/>Token</th>
    <th>Number</th>
    <td>Yes</td>
    <td>Maybe</td>
    <td>Yes</td>
    <td>Yes</td>
</tr>
<tr>
    <th>Operator</th>
    <td>Maybe</td>
    <td>Maybe</td>
    <td>Maybe</td>
    <td>Maybe</td>
</tr>
<tr>
    <th>Variable</th>
    <td>Yes</td>
    <td>Maybe</td>
    <td>Yes</td>
    <td>Yes</td>
</tr>
<tr>
    <th>Function</th>
    <td>No</td>
    <td>Maybe</td>
    <td>No</td>
    <td>No</td>
</tr>
</table>

## Handling Operators

Handling implicit multiplication when operator tokens are involved is tricky.  Under normal circumstances, an operator followed by an operator should not result in implicit multiplication.  For example, if you have "`1 + + 3`", this should be "`1 + 3`" (the second `+` being the unary positive, and is thus discarded).  It would be incorrect to insert a multiplier between the two `+` signs.

However, under other circumstances, you *do* want to insert a multipler.  The common case of "`(2)(3)`" should result in a multiplier being inserted in between to the inner two parentheses (which are both considered operators by the tokenizer).

Thus, a multiplier is inserted in conjunction with operators if:

- the previous token is a number, a variable, or a left associative unary operator (factorial, closing parenthesis, etc) and
- the current token is a number, a variable, or a right associative unary operator (logical not, opening parenthesis, etc) 

## Functions and Implicit multiplication

A multiplier token is never inserted after a function token, because the rules of [[argumentless functions]] make that it impossible for a function token to be followed by anything other than an opening parenthesis (an operator).
