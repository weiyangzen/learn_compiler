# Research: sources/llvm-project/mlir/lib/Conversion/GPUToNVVM/CMakeLists.txt

## Purpose
This build file defines the `MLIRGPUToNVVMTransforms` conversion library for lowering GPU and NVGPU-related device IR to NVVM/LLVM dialects.

## Important APIs/data structures
The library is created with `add_mlir_conversion_library`. It compiles `LowerGpuOpsToNVVMOps.cpp` and `WmmaOpsToNvvm.cpp`, and depends on generated conversion pass declarations.

## Control flow
CMake registers the library sources, declares pass generation dependency, and links conversion/dialect libraries needed for GPU, NVGPU, NVVM, math, memref, func, arith, LLVM common conversion, pass infrastructure, and transform utilities.

## Dependencies
The public link list includes `MLIRArithToLLVM`, `MLIRFuncToLLVM`, `MLIRGPUDialect`, `MLIRGPUToGPURuntimeTransforms`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRMathToNVVM`, `MLIRMemRefToLLVM`, `MLIRNVGPUDialect`, `MLIRNVGPUToNVVM`, `MLIRNVVMDialect`, `MLIRPass`, and `MLIRTransformUtils`.

## Integration points
This library provides the NVVM device conversion pass and pattern population APIs used by GPU module lowering pipelines targeting NVIDIA GPUs.

## Risks
The target intentionally pulls in both common GPU lowering and NVGPU/NVVM-specific lowerings; dependency mismatches can appear as missing pattern symbols, dialect registration problems, or pass link failures. Adding or removing WMMA/NVGPU functionality requires keeping the source and link lists aligned.

## Test/build signals
Successful compilation verifies the NVVM conversion implementation links with common GPU lowering, math-to-NVVM, NVGPU-to-NVVM, Func-to-LLVM, and MemRef-to-LLVM infrastructure.
