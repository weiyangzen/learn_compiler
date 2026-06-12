# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/TransformOps/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRNVGPUTransformOps` library, which builds transform dialect operations for NVGPU-specific transformations.

## Important APIs/data structures
The main build API is `add_mlir_dialect_library(MLIRNVGPUTransformOps ...)`. It compiles `NVGPUTransformOps.cpp`, declares the `MLIRNVGPUTransformOpsIncGen` generated dependency, and lists public link libraries for transform, affine, arithmetic, linalg, SCF, vector, parser, NVGPU, and NVGPU-to-NVVM conversion support.

## Control Flow
CMake creates the transform-ops library, points at the NVGPU TransformOps include directory, ensures generated transform-op definitions are available, and links all public dependencies needed by the compiled transform ops.

## Dependencies
The target depends on `MLIRAffineDialect`, `MLIRArithDialect`, `MLIRIR`, `MLIRLinalgDialect`, `MLIRNVGPUDialect`, `MLIRNVGPUTransforms`, `MLIRParser`, `MLIRSideEffectInterfaces`, `MLIRSCFDialect`, `MLIRSCFTransforms`, `MLIRTransformDialect`, `MLIRTransformDialectUtils`, `MLIRVectorTransforms`, and the conversion library `MLIRNVGPUToNVVM`.

## Integration Points
This target connects NVGPU-specific transform ops to the Transform dialect ecosystem and to NVGPU lowering/conversion infrastructure. Consumers of transform scripts or transform dialect extensions link this library to make NVGPU transform ops available.

## Risks
The broad public dependency list means missing or stale dependencies can produce either build failures or unnecessary coupling. Generated op dependency ordering is important because `NVGPUTransformOps.cpp` relies on TableGen-produced declarations.

## Test/build signals
The target should configure and compile after `MLIRNVGPUTransformOpsIncGen` is generated. Downstream signals include transform dialect tests that parse and apply NVGPU transform ops and conversion paths that require `MLIRNVGPUToNVVM`.
