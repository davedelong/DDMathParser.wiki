Expression Rewriting is the ability for expressions like `3 * $a / $a` to be rewritten as `3` without ever knowing what the value of `$a` is.  (See more info about rewriting [on Wikipedia](http://en.wikipedia.org/wiki/Rewriting))

`ExpressionRewriter` has two methods related to expression rewriting:

- `rewriteExpression(expression: Expression, substitutions: Substitutions, evaluator: Evaluator) -> Expression`
- `addRule(rule: RewriteRule)`

The first method is the primary gateway.  When handed an `Expression`, it will analyze it and attempt to make as many changes to the expression as possible.  It is conceivable that there may be rewriting rules that produce infinite loops, in which case `ExpressionRewriter` will abort the writing after a finite number of attempts.

The second method allows you to define your own rewriting rules at runtime; it takes a [[`RewriteRule`|Rewrite Rules]] value.
    
Replacement patterns do not need to contain any of the special symbols.  For example:

    [[DDMathEvaluator defaultMathEvaluator] addRewriteRule:@"0" forExpressionsMatchingTemplate:@"__exp1 - __exp1" condition:nil];
    
However, any symbol used in the replacement pattern *must* be used in the template.  Failure to do so will likely cause a crash.

## Rewrite Rules with Conditions

There are cases where expression rewriting can return incorrect results.  For example:

    __exp1 / __exp1 => 1
    
This will return the incorrect expression if `__exp1` would evaluate to `0`.  Similarly:

    nthroot(pow(__exp1, __exp2), __exp2) => abs(__exp1)
    
This is incorrect if `__exp1` evaluates to a negative number and `__exp2` evaluates to an odd number.  This is where the `condition` parameter to a rewrite rule comes in.  You can specify the condition that `__exp1 >= 0 || __exp2 % 2 == 0`.  In other words, in order for the rule to be applied, `__exp1` must evaluate to a positive number, or `__exp2` must be an even number.