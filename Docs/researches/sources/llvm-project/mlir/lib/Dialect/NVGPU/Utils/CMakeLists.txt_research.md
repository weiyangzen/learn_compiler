# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Utils/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRNVGPUUtils` library, currently containing MMA-related utility code for the NVGPU dialect.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRNVGPUUtils ...)` creates the build target.
- `MMAUtils.cpp` is the only source in this library.
- `ADDITIONAL_HEADER_DIRS` points into the MLIR arithmetic utilities include area.

## Control Flow
There is no runtime control flow. CMake declares the utility library, includes header directories, and publishes link dependencies needed by users of MMA utility APIs.

## Dependencies
The target publicly links `MLIRAffineDialect`, `MLIRLLVMDialect`, `MLIRNVGPUDialect`, `MLIRNVVMDialect`, `MLIRVectorDialect`, and `MLIRIR`.

## Integration Points
Downstream NVGPU conversion or transform code can link this library to use warp-matrix coordinate, register-fragment, and ldmatrix helper routines from `MMAUtils.cpp`.

## Risks
The `ADDITIONAL_HEADER_DIRS` path names `mlir/Dialect/Arithmetic/Utils`, which may be stale relative to the modern `Arith` naming used elsewhere. If no headers are included from that path it may be harmless, but changes in install layout could expose it.

## Test/build signals
The primary signal is successful build and downstream linkage of `MLIRNVGPUUtils`. Missing links generally appear as unresolved affine, NVVM, vector, or NVGPU symbols from `MMAUtils.cpp`.
