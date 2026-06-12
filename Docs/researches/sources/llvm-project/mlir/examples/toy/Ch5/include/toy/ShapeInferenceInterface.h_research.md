# Research: sources/llvm-project/mlir/examples/toy/Ch5/include/toy/ShapeInferenceInterface.h

## Purpose
Exposes generated C++ declarations for the Toy shape inference op interface.

## Important APIs/data structures
Includes `mlir/IR/OpDefinition.h` and generated `toy/ShapeInferenceOpInterfaces.h.inc` inside namespace `mlir::toy`.

## Control flow
No runtime control flow is present. The generated interface supplies the C++ wrapper used to detect and invoke `inferShapes()` on operations.

## Dependencies
Depends on TableGen output generated from `ShapeInferenceInterface.td`.

## Integration points
Included by `Dialect.h` so operations can declare the interface, and by `ShapeInferencePass.cpp` so the pass can `dyn_cast<ShapeInference>`.

## Risks
Namespace placement must match the TableGen interface namespace. Missing generated headers or target dependencies cause build failures.

## Test/build signals
Successful compilation of `ShapeInferencePass.cpp` and operation classes is the main signal. Runtime signal is `toy-shape-inference` finding and invoking interface methods.
