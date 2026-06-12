# Research: sources/llvm-project/mlir/lib/Dialect/MLProgram/Transforms/CMakeLists.txt

## Purpose
This file defines the `MLIRMLProgramTransforms` library containing MLProgram bufferization interface registration and global-operation pipeline optimizations.

## Important APIs/data structures
The main CMake API is `add_mlir_dialect_library`. The sources are `BufferizableOpInterfaceImpl.cpp` and `PipelineGlobalOps.cpp`. The target depends on `MLIRMLProgramPassIncGen`.

## Control Flow
CMake configures a transform library target and ensures generated pass declarations are available before compiling the pass implementation. Consumers can then link this library to register or run MLProgram transform functionality.

## Dependencies
The library links publicly against `MLIRBufferizationDialect`, `MLIRBufferizationTransforms`, `MLIRIR`, `MLIRMLProgramDialect`, and `MLIRPass`. These match the external bufferization models and the generated pass base used by `PipelineGlobalOps.cpp`.

## Integration Points
This target is consumed by tools and pipelines that need MLProgram transforms. It depends on the MLProgram dialect target from the sibling `IR` directory.

## Risks
Adding a transform source without updating this list leaves it out of the library. Missing generated pass dependencies can cause build races. Because linkage is public, dependency churn here can affect downstream link graphs.

## Test/build signals
Successful build of `MLIRMLProgramTransforms` validates generated pass includes and library dependencies. Pass pipeline tests and bufferization tests are the meaningful runtime signals.
