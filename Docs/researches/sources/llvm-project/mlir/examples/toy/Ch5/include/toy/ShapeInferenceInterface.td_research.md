# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/ShapeInferenceInterface.td

## Purpose
Defines the Toy `ShapeInference` op interface in TableGen.

## Important APIs/data structures
The key definition is `ShapeInferenceOpInterface : OpInterface<"ShapeInference">` with one method: `void inferShapes`.

## Control flow
At build time, MLIR TableGen generates C++ interface declarations and definitions. At runtime, operations that declare the interface implement `inferShapes()` in `Dialect.cpp`, and the shape inference pass invokes it.

## Dependencies
Includes `mlir/IR/OpBase.td` and is referenced from `Ops.td`.

## Integration points
Generated files are included by `ShapeInferenceInterface.h` and `ShapeInferencePass.cpp`. `AddOp`, `MulOp`, `CastOp`, and `TransposeOp` declare this interface in `Ops.td`.

## Risks
The interface mutates result types in-place and does not return failure, so bad assumptions surface as verifier/pass failures elsewhere. Adding new dynamic-shape ops requires declaring and implementing the interface.

## Test/build signals
Signals include successful generation of `ShapeInferenceOpInterfaces.h.inc` and `.cpp.inc`, plus optimization tests where dynamic Toy results become ranked tensors.
