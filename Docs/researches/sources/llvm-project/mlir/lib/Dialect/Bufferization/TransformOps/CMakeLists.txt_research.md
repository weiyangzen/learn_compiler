# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/TransformOps/CMakeLists.txt

## Purpose
Builds the Bufferization transform dialect operation library.

## Important APIs/data structures
Defines `MLIRBufferizationTransformOps` from `BufferizationTransformOps.cpp`. Declares generated dependency `MLIRBufferizationTransformOpsIncGen`.

## Control Flow
CMake compiles the transform op implementation, includes transform-op headers, ensures generated op classes are available, and links public dependencies needed by transform implementations.

## Dependencies
Links MLIR IR, Bufferization dialect/transforms, FunctionInterfaces, Linalg, Parser, SideEffectInterfaces, and TransformDialect.

## Integration Points
Tools that support transform dialect scripts link this target to make bufferization transform ops available through `registerTransformDialectExtension`.

## Risks
Missing generated dependency breaks build ordering. Missing `MLIRParser` or `MLIRTransformDialect` would surface when registering or parsing transform ops.

## Test/build signals
Successful target build is the static signal. Runtime signal is transform dialect registration and parsing/execution of generated bufferization transform ops.
