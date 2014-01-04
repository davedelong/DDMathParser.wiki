Expression Rewriting is the ability for expressions like `3 * $a / $a` to be rewritten as `3` without ever knowing what the value of `$a` is.  (See more info about rewriting [on Wikipedia](http://en.wikipedia.org/wiki/Rewriting))

`DDExpressionRewriter` has two methods related to expression rewriting:

- `-expressionByRewritingExpression:withEvaluator:`
- `-addRewriteRule:forExpressionsMatchingTemplate:condition:`

The first method, `expressionByRewritingExpression:withEvaluator` is the primary gateway.  When handed a `DDExpression`, it will analyze it and attempt to make as many changes to the expression as possible.  It is conceivable that there may be rewriting rules that produce infinite loops, in which case `DDExpressionRewriter` will abort the writing after a finite number of attempts.

The second method allows you to define your own rewriting rules at runtime.  The first parameter dictates what the returned expression will look like.  The second parameter describes when the rule should be applied.  For example, your code may describe this rule:

    NSString *template = @"pow(__exp1, 2)";
    NSString *pattern = @"__exp1 * __exp1";
    [[DDExpressionRewriter defaultRewriter] addRewriteRule:pattern forExpressionsMatchingTemplate:template condition:nil];
    
Now, whenever the evaluator sees an expression of the form `pow([anything], 2)`, it'll replace it with `[anything] * [anything]`.  Notice how the `__exp1` symbol is used both in the template and the replacement pattern.  Wherever `__exp1` is seen in the pattern, it'll be replaced with the appropriate expression extracted from the original expression.

The rewrite rules look for certain symbols in the template and replacement pattern.  They are:

- `__num*` - any numeric literal
- `__func*` - any function
- `__var*` - any variable
- `__exp*` - any expression

The rewrite rule will make sure that all of the expressions in the source expression match the rule exactly before proceding.  For example, if we have the rewrite rule of:

    __exp1 * __exp1 * __exp1 => pow(__exp1, 3)
    
This will match these expressions:

    sin(π) * sin(π) * sin(π)
    (1+1) * (1+1) * (1+1)
    
But it will not match these:

    sin(π) * sin(π) * cos(π)
    (1+1) * (1+1) * (0+2)
    
Replacement patterns do not need to contain any of the special symbols.  For example:

    [[DDMathEvaluator defaultMathEvaluator] addRewriteRule:@"0" forExpressionsMatchingTemplate:@"__exp1 - __exp1" condition:nil];
    
However, any symbol used in the replacement pattern *must* be used in the template.  Failure to do so will likely cause a crash.

## Rewrite Rules with Conditions

There are cases where expression rewriting can return incorrect results.  For example:

    __exp1 / __exp1 => 1
    
This will return the incorrect expression if `__exp1` would evaluate to `0`.  Similarly:

    nthroot(pow(__exp1, __exp2), __exp2) => abs(__exp1)
    
This is incorrect if `__exp1` evaluates to a negative number and `__exp2` evaluates to an odd number.  This is where the `condition` parameter to a rewrite rule comes in.  You can specify the condition that `__exp1 >= 0 || __exp2 % 2 == 0`.  In other words, in order for the rule to be applied, `__exp1` must evaluate to a positive number, or `__exp2` must be an even number.