# Research: sources/llvm-project/mlir/examples/toy/Ch4/mlir/Dialect.cpp

## Purpose
Implements the Toy MLIR dialect runtime pieces for Chapter 4: dialect initialization, operation builders, custom assembly parsing/printing, verification, shape inference hooks, call/inlining support, and generated op class inclusion.

## Important APIs/data structures
Key APIs are `ToyDialect::initialize`, `ToyInlinerInterface`, `parseBinaryOp`, `printBinaryOp`, op-specific `build`, `parse`, `print`, `verify`, and `inferShapes` methods. Important operations include `ConstantOp`, `AddOp`, `MulOp`, `CastOp`, `FuncOp`, `GenericCallOp`, `ReturnOp`, and `TransposeOp`.

## Control flow
Dialect initialization registers TableGen-generated ops and the inliner interface. Binary op parsing accepts either a single common type or a functional type. Builders usually create initially unranked `f64` tensors. Verifiers enforce constant attribute/result shape consistency, return signature matching, and transpose result shape. Shape inference mutates result types after operand shapes become ranked.

## Dependencies
Depends on MLIR IR, parser/printer, call/function interfaces, inlining utilities, builtin tensor types, and generated `toy/Dialect.cpp.inc` plus `toy/Ops.cpp.inc`.

## Integration points
Used by `MLIRGen.cpp` when creating Toy ops, by `ShapeInferencePass.cpp` through `inferShapes`, by the inliner pass through `ToyInlinerInterface`, and by canonicalization/lowering passes that rely on op traits and interfaces.

## Risks
Most result types start unranked, so missing shape inference can block later passes. `TransposeOp::inferShapes` casts to `RankedTensorType` and assumes operands are ready. Return verification permits unranked compatibility, which defers some errors.

## Test/build signals
Build depends on generated dialect/op includes. Useful signals are `toyc-ch4 -emit=mlir`, `toyc-ch4 -emit=mlir -opt`, MLIR verifier failures, and canonical/parser round-trip tests for custom assembly.
