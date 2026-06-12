# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/Dialect.cpp

## Purpose
Implements the chapter 7 Toy MLIR dialect: operation parsing/printing/building/verifying, inlining behavior, constant materialization, shape inference hooks, and the custom `toy.struct` type.

## Important APIs/Data Structures
Key pieces are `ToyInlinerInterface`, shared binary op parser/printer helpers, op methods for `ConstantOp`, `AddOp`, `CastOp`, `FuncOp`, `GenericCallOp`, `MulOp`, `ReturnOp`, `StructAccessOp`, and `TransposeOp`, `StructTypeStorage`, `StructType`, and `ToyDialect::initialize/materializeConstant`.

## Control Flow
Dialect initialization registers generated ops, the inliner interface, and `StructType`. Inlining accepts all Toy calls/regions and replaces inlined returns with returned values. Op methods parse/print custom assembly, infer shapes by rewriting result types, verify return and struct invariants, and materialize tensor or struct constants.

## Dependencies
Depends on generated dialect/op definitions, MLIR attributes, builtins, dialect implementation, function/call interfaces, inlining utilities, LLVM ADT support, and Toy ODS declarations.

## Integration Points
Loaded by `toyc.cpp` into the MLIR context. Used by MLIRGen, canonicalization, inlining, shape inference, lowering, MLIR parser/printer, and constant folding.

## Risks
Struct constants recursively verify tensor/struct attributes and must stay aligned with `StructConstantOp` and `StructType`. `ConstantOp::inferShapes` casts the value type to `TensorType`, so struct constants do not use that path. Calls assume function result types are already meaningful.

## Test/Build Signals
Compile failures expose ODS/C++ mismatches. Runtime signals include MLIR parser/printer round trips, verifier diagnostics for bad constants/returns/struct access, inliner behavior, and shape inference output.
