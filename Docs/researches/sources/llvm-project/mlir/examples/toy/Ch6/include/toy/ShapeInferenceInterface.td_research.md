# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/ShapeInferenceInterface.td

## Purpose
Defines the Chapter 6 Toy `ShapeInference` op interface in TableGen. The contents match the listed Chapter 5 interface definition.

## Important APIs/data structures
The key definition is `ShapeInferenceOpInterface : OpInterface<"ShapeInference">` with one method, `void inferShapes`.

## Control flow
MLIR TableGen generates interface declarations/definitions at build time. Runtime passes invoke the generated interface on ops that declare it.

## Dependencies
Includes `mlir/IR/OpBase.td` and is referenced by `Ops.td`.

## Integration points
Supports `AddOp`, `MulOp`, `CastOp`, and `TransposeOp` shape inference used before affine and LLVM lowering.

## Risks
The interface cannot report failure directly. New dynamic-shape ops need both ODS declaration and C++ implementation.

## Test/build signals
Signals include generated interface files and end-to-end lowering that requires inferred ranked tensor shapes.
