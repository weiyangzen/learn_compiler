# Research: sources/llvm-project/mlir/include/mlir/Dialect/Math/IR/MathOps.td

## Purpose
This TableGen file defines the Math dialect operations for scalar, vector, and tensor mathematical functions beyond basic arithmetic.

## Important APIs/data structures
Local operation templates include `Math_Op`, integer unary/binary templates, floating classification, floating unary/binary/ternary templates, and a ternary-with-rounding template for `fma`. Concrete ops include floating absolute, trig/hyperbolic functions, inverse functions, exponentials, logarithms, sqrt/rsqrt, rounding/truncation, `fma`, `fpowi`, integer abs/power/bit-count operations, classification ops, `clampf`, `copysign`, `sincos`, `erf`, and `erfc`.

## Control flow
Most ops are pure and elementwise mappable. Assembly formats generally parse operands, optional fast-math flags, optional rounding mode for `fma`, attributes, and result type. Many ops request folders, enabling constant folding and canonicalization. `sincos` returns two results and provides an extra method to expose the operand/result element type.

## Dependencies
The file includes Arith base definitions and fast-math interfaces, Math base, infer type interface, vector interfaces, and side-effect interfaces. Operations use TableGen constraints such as float-like, bool-like, integer/index-like, and elementwise mappable traits.

## Integration points
These ops are consumed by Math transforms, lowering passes, canonicalizers, vector/tensor elementwise mapping, and target conversions. Fast-math and rounding metadata integrate with arith and backend lowering semantics.

## Risks
Floating semantics are subtle: folders and algebraic rewrites must respect fast-math flags, rounding modes, NaN/Inf behavior, and backend differences. Tensor/vector elementwise behavior requires shape/type consistency. Low-precision types may need expansion before lowering.

## Test/build signals
Signals include TableGen op generation, parser/printer tests for each assembly form, constant folder tests, fast-math and rounding-mode tests, vector/tensor elementwise tests, and transform tests that expand or approximate supported operations.
