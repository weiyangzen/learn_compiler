# Research: sources/llvm-project/mlir/include/mlir/Dialect/Complex/IR/ComplexOps.td

## Purpose
Defines the operation set for the Complex dialect, covering complex construction, extraction, arithmetic, comparison, transcendental functions, and range-related operations.

## Important APIs/Data Structures
Key TableGen classes are `Complex_Op`, `ComplexArithmeticOp`, and `ComplexUnaryOp`. Concrete ops include `AbsOp`, `AddOp`, `Atan2Op`, `BitcastOp`, `ConstantOp`, `CosOp`, `CreateOp`, `DivOp`, `EqualOp`, `ExpOp`, `Expm1Op`, `ImOp`, `LogOp`, `Log1pOp`, `MulOp`, `NegOp`, `NotEqualOp`, `PowOp`, `PowiOp`, `ReOp`, `RsqrtOp`, `SignOp`, `SinOp`, `SqrtOp`, `SubOp`, `TanhOp`, `TanOp`, `ConjOp`, and `AngleOp`.

## Control Flow
TableGen generates op classes, builders, traits, parsers/printers, verifiers, folders, canonicalizers, and documentation. Runtime flow is expression-like: most ops are pure SSA operations with type traits enforcing complex operand/result consistency.

## Dependencies
Depends on Complex base/attributes, Arith constraints, builtin type constraints, infer-type and side-effect interfaces, and common MLIR op base definitions.

## Integration Points
Consumed by Complex dialect generated includes and downstream lowerings to Arith/Math/LLVM or target-specific complex libraries.

## Risks
Numerical semantics are subtle for complex division, powers, branch cuts, comparisons, and range flags. Type inference and folding must preserve element types and avoid silently accepting non-complex operands.

## Test/Build Signals
Build signals include `ComplexOps.h.inc`/`.cpp.inc` generation. Tests should cover parse/print, verification, folding/canonicalization, and lowering of representative unary, binary, constant, and extraction ops.
