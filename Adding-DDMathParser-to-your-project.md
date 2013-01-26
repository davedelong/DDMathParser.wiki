Simply copy the "DDMathParser" subfolder into your project, `#import "DDMathParser.h"`, and you're good to go.  A demo target is included as part of the project.  It shows how to evaluate a user-entered string, with support for variables.

Alternatively, you can add DDMathParser as a submodule to your git repository, which will make it very easy to stay on top of the latest changes.  [This question on StackOverflow.com](http://stackoverflow.com/q/6975796/115730) has an excellent write-up on how to do that.

## Compatibility

### Supported OS versions:

- iOS 5 and later
- OS X 10.7 and later

### Memory management modes

`DDMathParser` is compatible with all memory management models (MRC, ARC, and GC) from a single code base.  It is unnecessary to use the ARC migration tool.

### Compilers

`DDMathParser` has been tested with the latest versions of the Clang compilers.  It no longer supports GCC.