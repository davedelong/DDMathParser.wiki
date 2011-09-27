The parser recognizes implicit multiplication.  For example, we can write `3(4)` and understand that the answer should be `12`.  Implicit multiplication is applied when a number, variable, or closing parenthesis are followed by either a number, variable, function, or opening parenthesis.

Implicit multiplication is quite simple to recognize.  We only need 2 tokens in order to recognize it:

<table>
<tr>
  <th>Previous Token</th>
  <th>Current Token</th>
  <th>Inject Multiplier?</th>
</tr>

<tr><td rowspan=5>number</td><td>number</td><td>yes</td></tr>
<tr><td>operator</td><td>no</td></tr>
<tr><td>variable</td><td>yes</td></tr>
<tr><td>function</td><td>yes</td></tr>
<tr><td>(</td><td>yes</td></tr>

<tr><td rowspan=5>operator</td><td>number</td><td>no</td></tr>
<tr><td>operator</td><td>no</td></tr>
<tr><td>variable</td><td>no</td></tr>
<tr><td>function</td><td>no</td></tr>
<tr><td>(</td><td>no</td></tr>

<tr><td rowspan=5>variable</td><td>number</td><td>yes</td></tr>
<tr><td>operator</td><td>no</td></tr>
<tr><td>variable</td><td>yes</td></tr>
<tr><td>function</td><td>yes</td></tr>
<tr><td>(</td><td>yes</td></tr>

<tr><td rowspan=5>function</td><td>number</td><td>no</td></tr>
<tr><td>operator</td><td>no</td></tr>
<tr><td>variable</td><td>no</td></tr>
<tr><td>function</td><td>no</td></tr>
<tr><td>(</td><td>no</td></tr>

<tr><td rowspan=5>)</td><td>number</td><td>yes</td></tr>
<tr><td>operator</td><td>no</td></tr>
<tr><td>variable</td><td>yes</td></tr>
<tr><td>function</td><td>yes</td></tr>
<tr><td>(</td><td>yes</td></tr>

</table>