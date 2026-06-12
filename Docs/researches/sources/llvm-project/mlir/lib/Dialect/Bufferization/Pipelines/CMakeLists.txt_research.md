# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Pipelines/CMakeLists.txt

## Purpose
Builds the Bufferization pipeline registration library.

## Important APIs/data structures
Defines `MLIRBufferizationPipelines` from `BufferizationPipelines.cpp` with `add_mlir_dialect_library`.

## Control Flow
CMake compiles the pipeline implementation, exposes the bufferization include directory, and links public libraries required to construct pass pipelines.

## Dependencies
Links `MLIRBufferizationDialect`, `MLIRBufferizationTransforms`, `MLIRMemRefTransforms`, `MLIRFuncDialect`, `MLIRPass`, and `MLIRTransforms`.

## Integration Points
Downstream tools link this target to register named bufferization pipelines without directly depending on every individual pass implementation.

## Risks
The pipeline library does not itself define the underlying passes; it depends on transform libraries being linked. Missing `MLIRMemRefTransforms` would break `expand-realloc` construction.

## Test/build signals
Successful build confirms link closure. Runtime signal is that `buffer-deallocation-pipeline` appears in pass-pipeline registration and can be parsed by MLIR tools.
