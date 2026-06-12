# Research: sources/llvm-project/mlir/lib/Conversion/VectorToGPU/CMakeLists.txt

## Purpose

This CMake file declares the `MLIRVectorToGPU` conversion library. The library builds the implementation that converts selected Vector dialect matmul-related IR to GPU dialect MMA operations or NVGPU-compatible `mma.sync` forms.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRVectorToGPU ...)`: defines the conversion target.
- Source file: `VectorToGPU.cpp`.
- `ADDITIONAL_HEADER_DIRS`: points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/VectorToGPU`.
- `LINK_COMPONENTS Core`: links LLVM Core support.
- `LINK_LIBS PUBLIC`: lists MLIR dialect, utility, transform, and vector libraries required by the converter.

## Control Flow

CMake compiles `VectorToGPU.cpp` into `MLIRVectorToGPU`, includes the public conversion headers, links LLVM Core, and exposes MLIR dependencies publicly to downstream users.

## Dependencies

The target links Arith, GPU, LLVM, MemRef, NVGPU, NVGPU utilities, Transforms, Vector dialect, Vector transforms, and Vector utilities. These match the implementation's use of arithmetic ops, GPU/NVGPU MMA ops, memref loads/stores, vector canonicalization helpers, slice analysis, and topological sorting.

## Integration Points

The target is consumed by passes or tools that call Vector-to-GPU pattern population or conversion helpers. Its public dependencies are necessary because the conversion creates GPU/NVGPU dialect operations and uses vector transform utilities.

## Risks

- Adding new lowering paths in `VectorToGPU.cpp` may require additional link libraries here.
- Missing `MLIRNVGPUUtils` or vector transform libraries would break helper calls used by the NVGPU path.
- The file does not list generated pass dependencies directly; it relies on normal conversion pass include generation being available through the broader build.

## Test/build signals

Successful build of `MLIRVectorToGPU` validates that the conversion implementation has all declared dialect and utility dependencies. Tests should instantiate the pass or call conversion APIs for both regular GPU MMA and NVGPU `mma.sync` paths to ensure linked dependencies are complete.
