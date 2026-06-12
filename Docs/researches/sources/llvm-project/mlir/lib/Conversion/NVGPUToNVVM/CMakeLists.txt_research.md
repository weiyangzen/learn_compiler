# Research: sources/llvm-project/mlir/lib/Conversion/NVGPUToNVVM/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRNVGPUToNVVM` conversion library, which builds the NVGPU-to-NVVM lowering implementation.

## Important APIs/data structures
- `add_mlir_conversion_library(MLIRNVGPUToNVVM ...)` declares the conversion target.
- `NVGPUToNVVM.cpp` is the single implementation source.
- `DEPENDS MLIRConversionPassIncGen` provides generated pass definitions.
- `LINK_COMPONENTS Core` links the required LLVM component.
- Public MLIR link libraries expose GPU, NVGPU, NVVM, LLVM conversion, SCF transform, Arith, Pass, and transform dependencies.

## Control Flow
CMake registers the source file, include root, generated-pass dependency, LLVM component, and MLIR library dependencies. Runtime behavior is supplied entirely by `NVGPUToNVVM.cpp`.

## Dependencies
The target links `MLIRGPUDialect`, `MLIRGPUToGPURuntimeTransforms`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRNVGPUDialect`, `MLIRNVVMDialect`, `MLIRArithDialect`, `MLIRPass`, `MLIRSCFTransforms`, and `MLIRTransforms`. These correspond to address-space conversion helpers, LLVM conversion patterns, NVGPU/NVVM ops, arithmetic ops, and SCF structural conversion.

## Integration Points
This library is consumed by MLIR tools or aggregate conversion libraries that lower NVIDIA GPU-specific MLIR operations to NVVM dialect operations. Its generated pass dependency connects the implementation to conversion pass registration.

## Risks
Because the source file uses many dialects and conversion helpers, stale link dependencies are likely to surface as link errors rather than obvious compile errors. Removing SCF transform or GPU runtime transform dependencies would affect type conversion and address-space conversion support.

## Test/build signals
Build success of `MLIRNVGPUToNVVM` confirms the conversion target has the required generated pass and linked dialects. Functional tests should run NVGPU-to-NVVM pipelines covering matrix, async copy, mbarrier, TMA, and warpgroup operations.
