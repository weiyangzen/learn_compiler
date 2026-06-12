# Research: sources/llvm-project/mlir/examples/toy/Ch6/include/toy/ShapeInferenceInterface.h

## Purpose
Exposes generated Chapter 6 C++ declarations for the Toy shape inference op interface.

## Important APIs/data structures
Includes `mlir/IR/OpDefinition.h` and generated `toy/ShapeInferenceOpInterfaces.h.inc` inside `mlir::toy`.

## Control flow
No direct runtime control flow. Generated interface wrappers enable `dyn_cast<ShapeInference>` and calls to `inferShapes()`.

## Dependencies
Depends on generated output from `ShapeInferenceInterface.td`.

## Integration points
Included by `Dialect.h` and shape inference pass code so ops can declare and implement inference behavior.

## Risks
Namespace and generated include names must match TableGen configuration. Missing generated dependencies break compile order.

## Test/build signals
Successful compilation of Ch6 dialect and shape inference sources validates this header.
