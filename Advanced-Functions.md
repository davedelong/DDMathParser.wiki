### Custom Functions

By default, `DDMathParser` will automatically recognize any "identifier" as a function, even if no such function is defined. For example, the following will happily become an `Expression` with no complaints:

    let e = try Expression(string: "foo() + bar() - baz() * bip()")
    
Of course, this will fail to *evaluate*, unless you define what the `foo`, `bar`, `baz`, and `bip` functions are.

Custom functions are defined on `Evaluator` instances. A custom function has a name and a closure to perform the evaluation:

    var evaluator = Evaluator()
    evaluator.registerFunction("foo", functionEvaluator: { (arguments: Array<Expression>, substitutions: Substitutions, evaluator: Evaluator) throws -> Double?
        ...
    })
    
The closure takes three arguments:

1. The arguments to the function, as un-evaluated `Expression` objects
2. Any substitutions for variable values
3. The `Evaluator` performing the evaluation. You should always prefer to use this `Evaluator` within the closure, rather than capturing the external `Evaluator` instance within the closure.

This closure both `throws` errors and returns optionals.

- If you can successfully evaluate the function and its arguments, return that value as a `Double`.
- If evaluation would encounter a critical error (such as the incorrect number of arguments, attempting to divide by zero, etc), then `throw` the appropriate `EvaluationError` (or a custom `ErrorType` of your own making).
- If you wish to opt-out of evaluating this function and allow the dynamic resolution mechanism to kick in, return `nil`.

You cannot register functions on the default `Evaluator` instance.

### Function Aliases

Some function names are really long, like `hacovercosin`. You can use the `registerAlias(_:forFunctionName:)` method on `Evaluator` to define new ways of recognizing functions. For example:

    var evaluator = Evaluator()
    evaluator.registerAlias("hcvcs", forFunctionName: "hacovercosin")
    
Now this `Evaluator` would be able to evaluate `hcvcs(42)`.

You cannot register aliases on the default `Evaluator` instance.
