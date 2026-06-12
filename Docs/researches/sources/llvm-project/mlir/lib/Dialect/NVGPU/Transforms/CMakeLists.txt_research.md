# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRNVGPUTransforms` dialect library. It groups the NVGPU transform and pass implementation sources into a single build target.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRNVGPUTransforms ...)` is the primary build API.
- Source members are `CreateAsyncGroups.cpp`, `MemoryAccessOpInterfacesImpl.cpp`, `OptimizeSharedMemory.cpp`, `MmaSyncTF32Transform.cpp`, and `Utils.cpp`.
- `DEPENDS MLIRNVGPUPassIncGen` ensures generated pass declarations are available before compilation.
- Public link libraries expose dialect and utility dependencies to consumers.

## Control Flow
CMake collects the listed implementation files, adds NVGPU header directories, wires generated pass dependencies, and links required MLIR component libraries. There is no runtime control flow; the file controls target construction and link visibility.

## Dependencies
The target publicly links `MLIRArithDialect`, `MLIRGPUDialect`, `MLIRIR`, `MLIRMemRefDialect`, `MLIRNVGPUDialect`, `MLIRPass`, `MLIRTransforms`, `MLIRVectorDialect`, and `MLIRVectorUtils`.

## Integration Points
Consumers that link `MLIRNVGPUTransforms` receive the async group conversion, memory access interface external models, shared-memory optimization pass, TF32 MMA pattern population, and shared transform utilities. The dependency on `MLIRNVGPUPassIncGen` connects this target to TableGen-generated pass interfaces.

## Risks
Adding a new transform implementation without updating this list will compile locally only if included elsewhere, but the library target will omit it. Missing public link dependencies can surface as downstream link failures because several source files expose APIs declared in NVGPU transform headers.

## Test/build signals
The strongest signal is successful configuration and build of `MLIRNVGPUTransforms`. Link failures involving NVGPU passes, vector utilities, or pass generated symbols usually point back to this file or to its dependency list.
