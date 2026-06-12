# Research: sources/llvm-project/mlir/lib/Dialect/Math/IR/MathOps.cpp

## Purpose
This file implements Math operation folding hooks and constant materialization. It provides compile-time folding for many scalar and splat tensor/vector math operations using `APFloat` and `APInt`.

## Important APIs/data structures
The generated op classes come from `MathOps.cpp.inc`. Important folding methods include `AbsFOp::fold`, `AbsIOp::fold`, trigonometric and hyperbolic folders, `Atan2Op::fold`, `SincosOp::fold`, integer bit-count folders, logarithm/exponential folders, `IPowIOp::fold`, floating predicates such as `IsFiniteOp::fold`, `IsInfOp::fold`, `IsNaNOp::fold`, `IsNormalOp::fold`, rounding folders, and `FPowIOp::fold`. `MathDialect::materializeConstant` creates `ub.poison` for poison attributes or `arith.constant` otherwise.

## Control Flow
Most folders delegate to common constant-folding helpers with lambdas over `APFloat` or `APInt`. Floating functions generally fold only IEEE single and double semantics and return no fold for unsupported semantics. Domain-sensitive folders avoid folding negative inputs for log/sqrt/rsqrt where this file chooses not to materialize invalid-domain results. Multi-result `SincosOp` folds into paired sin/cos attributes only when both results fold.

## Dependencies
The file depends on Arith IR, common folder utilities, Math IR, UB ops, MLIR builders, and `<optional>`. It uses host libm functions such as `sin`, `cos`, `pow`, `log`, and their `float` variants through standard headers included transitively.

## Integration Points
Folding hooks run during canonicalization, constant folding, and pattern application across MLIR pipelines. Constant materialization integrates Math dialect folding with Arith and UB dialect constants.

## Risks
Folds are sensitive to floating-point semantics and host math behavior for IEEE single/double. Unsupported float semantics intentionally skip many folds. Domain guards are conservative in some places, and integer power folding avoids ambiguous `i1` signed semantics and some negative-power edge cases. Any change to op semantics must be reflected in these folders.

## Test/build signals
Canonicalization/folding tests should cover scalar and shaped constants, unsupported float types, NaN/inf predicates, integer power edge cases, `sincos` multi-result folding, and poison materialization. Build success depends on generated `MathOps.cpp.inc` and Arith/UB linkage.
