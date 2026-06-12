# Research: sources/llvm-project/mlir/include/mlir/Dialect/Math/IR/Math.h

## Purpose
This is the main public C++ header for the Math dialect. It exposes the generated dialect declaration and generated operation classes.

## Important APIs/data structures
The header includes generated `MathOpsDialect.h.inc` and, under `GET_OP_CLASSES`, generated `MathOps.h.inc`. It also includes Arith, builtin types, dialect/op support, infer-type, side-effect, and vector interfaces.

## Control flow
There is no runtime logic. The header orders dependencies before generated declarations so math ops can refer to arith fast-math attributes, type inference, vector interfaces, and side-effect traits.

## Dependencies
Dependencies include MLIR bytecode op interface, Arith IR, builtin type support, core dialect/op support, and generated files from the Math IR CMake target.

## Integration points
Clients include this file to create, match, fold, rewrite, lower, or register Math operations such as transcendental, rounding, classification, and fused multiply-add ops.

## Risks
Generated op declarations depend on the included interfaces. Missing or reordered includes can cause compile failures when TableGen-generated declarations reference interface types.

## Test/build signals
Compilation of Math dialect implementation and transform users validates this header. Parser/printer and folding tests for Math ops validate generated declarations against runtime implementations.
