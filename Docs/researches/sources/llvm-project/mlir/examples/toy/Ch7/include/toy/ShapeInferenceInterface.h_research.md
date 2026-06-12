# Research: sources/llvm-project/mlir/examples/toy/Ch7/include/toy/ShapeInferenceInterface.h

## Purpose
Declares the generated Toy shape inference op interface for chapter 7.

## Important APIs/Data Structures
Includes `mlir/IR/OpDefinition.h` and generated `toy/ShapeInferenceOpInterfaces.h.inc` inside namespace `mlir::toy`.

## Control Flow
No local runtime flow exists. The generated include declares the `ShapeInference` interface used by operations and the shape inference pass.

## Dependencies
Depends on the TableGen output from `ShapeInferenceInterface.td` and MLIR op definition support.

## Integration Points
Included by `Dialect.h` for op interface declarations and by `ShapeInferencePass.cpp` to call `inferShapes()` through the generated interface.

## Risks
Generated include must be produced before compilation. Interface method names must match implementations in `Dialect.cpp`.

## Test/Build Signals
Compile errors expose missing generated files or mismatched interface methods. Runtime pass tests validate that ops implementing the interface can be discovered and invoked.
