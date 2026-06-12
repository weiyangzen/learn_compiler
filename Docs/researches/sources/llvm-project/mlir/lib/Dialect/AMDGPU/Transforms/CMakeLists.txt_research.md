# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Transforms/CMakeLists.txt

## Purpose
Builds the AMDGPU transform library.

## Important APIs/data structures
Defines `MLIRAMDGPUTransforms` from atomics emulation, maskedload lowering, memory access interface external models, and strided metadata resolution sources.

## Control Flow
CMake declares `add_mlir_dialect_library` with generated pass dependencies and public link libraries.

## Dependencies
Depends on `MLIRAMDGPUTransformsIncGen` and links AMDGPU dialect/utils, affine utilities, Arith, MemRef, SCF, Vector, ControlFlow, Func, IR, Pass, Transforms, and TransformUtils.

## Integration Points
The target exports AMDGPU pass implementations and external interface registration for use by MLIR pipelines.

## Risks
The source list and link dependencies must stay aligned with pass implementations. Missing generated pass dependency can break parallel builds.

## Test/build signals
Successful build of `MLIRAMDGPUTransforms` and pass-pipeline tests invoking AMDGPU transform passes are the main signals.
