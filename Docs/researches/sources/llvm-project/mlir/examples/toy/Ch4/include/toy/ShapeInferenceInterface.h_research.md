# Research: sources/llvm-project/mlir/examples/toy/Ch4/include/toy/ShapeInferenceInterface.h

## Purpose
Provides the C++ include wrapper for the Ch4 Toy shape inference operation interface declarations generated from TableGen.

## Important APIs/Data Structures
- Includes `mlir/IR/OpDefinition.h` for operation interface support.
- Includes generated `toy/ShapeInferenceOpInterfaces.h.inc` inside namespace `mlir::toy`.
- Exposes the generated `ShapeInferenceOpInterface` C++ type and related declarations.

## Control Flow
The header has no direct control flow. Operations that declare the interface in `Ops.td` receive generated methods, and passes can query/call the interface at runtime.

## Dependencies
Depends on `ShapeInferenceInterface.td` being processed by CMake into `ShapeInferenceOpInterfaces.h.inc`. Also depends on MLIR operation definition infrastructure.

## Integration Points
Included by Ch4 `Dialect.h`, which makes the shape inference interface available to generated Toy operation classes and pass code.

## Risks
If the generated `.inc` file is absent or produced under a different include path, this header fails to compile. Namespace placement must match the generated declarations and ODS `cppNamespace` expectations.

## Test/Build Signals
Build signal is successful compilation of Ch4 files including `toy/Dialect.h`. Runtime signal is pass code being able to `dyn_cast` or otherwise use `ShapeInferenceOpInterface` on compatible Toy operations.
