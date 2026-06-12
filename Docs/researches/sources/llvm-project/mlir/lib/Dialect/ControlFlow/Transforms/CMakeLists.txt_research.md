# Research: sources/llvm-project/mlir/lib/Dialect/ControlFlow/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRControlFlowTransforms` dialect library for ControlFlow transform support.

## Important APIs/data structures
The build unit is `add_mlir_dialect_library(MLIRControlFlowTransforms ...)`. It compiles `BufferDeallocationOpInterfaceImpl.cpp`, `BufferizableOpInterfaceImpl.cpp`, and `StructuralTypeConversions.cpp`.

## Control flow
CMake collects the three transform implementation files, declares the public header directory under `mlir/Dialect/ControlFlow/Transforms`, and links the required MLIR libraries publicly so downstream users can consume the transform extension APIs.

## Dependencies
The target links `MLIRBufferizationDialect`, `MLIRBufferizationTransforms`, `MLIRControlFlowDialect`, `MLIRMemRefDialect`, and `MLIRIR`.

## Integration points
This target is the build integration point for ControlFlow transform extensions, including bufferization/deallocation external models and structural type conversion patterns. Other MLIR libraries or tools can link `MLIRControlFlowTransforms` to obtain those registration functions and patterns.

## Risks
The dependency list must stay synchronized with implementation includes and constructed ops. Missing an indirect dependency can produce link failures in shared-library or component builds. Adding new transform source files requires updating this list.

## Test/build signals
A successful MLIR build of `MLIRControlFlowTransforms` verifies source inclusion and link dependencies. Downstream conversion and bufferization tests provide behavioral coverage.
