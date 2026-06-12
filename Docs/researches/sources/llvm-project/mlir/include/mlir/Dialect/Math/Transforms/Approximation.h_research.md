# Research: sources/llvm-project/mlir/include/mlir/Dialect/Math/Transforms/Approximation.h

## Purpose
This header declares polynomial approximation rewrite patterns for selected Math dialect operations.

## Important APIs/data structures
It defines `ErfPolynomialApproximation : OpRewritePattern<math::ErfOp>` and `ErfcPolynomialApproximation : OpRewritePattern<math::ErfcOp>`, each overriding `matchAndRewrite`.

## Control flow
When installed in a rewrite pattern set, each pattern matches its target op and rewrites it to an approximation sequence in the implementation file. The header only declares the pattern classes and constructors inherited from `OpRewritePattern`.

## Dependencies
The header depends on `Math.h` for `ErfOp` and `ErfcOp`, and `PatternMatch.h` for `OpRewritePattern` and `PatternRewriter`.

## Integration points
These patterns integrate with Math polynomial approximation population APIs and passes declared in `Passes.h`. They allow implementations to replace expensive or unsupported math functions with polynomial forms.

## Risks
Approximation patterns may trade exact semantics for performance or target support. Implementations must carefully handle input ranges, type support, vector/tensor elementwise behavior, and numerical accuracy.

## Test/build signals
Compile-time signal is successful pattern declaration use. Functional tests should verify that `math.erf` and `math.erfc` are rewritten when approximation patterns are enabled and that generated IR has expected numerical structure and type preservation.
