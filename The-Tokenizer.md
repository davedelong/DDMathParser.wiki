Tokenization is the first phase of parsing.  It's the point where characters are extracted from the source string and grouped.  There are four kinds of tokens:

1. numbers
2. functions
3. variables
4. operators

## Numbers

All numbers extracted from the source string are positive, and are defined as anything that matches the following regular expression:

    \d*\.\d*([eE][-+]?\d+)?
    
It should be noted here that "`.`" is a valid number and is interpreted as `0`.
    
No effort is made to allow for locale-sensitive numbers.  Allowing things like thousands groupings or the comma as the decimal seperator can introduce ambiguity in the parser.  For example, if "`,`" were recognized as the decimal seperator, then this is ambiguous:

    max(1,2,3)
    
Should that be parsed as the maximum of three numbers (`1`, `2`, and `3`), or the maximum of two (`1.2` and `3`, or `1` and `2.3`)?  Similar problems arise when dealing with thousands groupings.  As such, numbers are not locale-sensitive.

## Functions

