# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/TransformOps/CMakeLists.txt

## Purpose
Configures generation and documentation for Bufferization transform dialect operations.

## Important APIs/Data Structures
Generates `BufferizationTransformOps.h.inc` and `.cpp.inc`, registers `MLIRBufferizationTransformOpsIncGen`, and emits transform dialect op docs.

## Control Flow
CMake invokes TableGen on `BufferizationTransformOps.td` and makes the generated includes available to the transform extension implementation.

## Dependencies
It depends on MLIR transform op TableGen support and the local Bufferization transform op definitions.

## Integration Points
The generated target is consumed by the Bufferization transform ops library and by documentation builds.

## Risks
Mismatched generated include names break `BufferizationTransformOps.h` and implementation files.

## Test/Build Signals
Successful generation of both transform op include files and docs validates this CMake file.
