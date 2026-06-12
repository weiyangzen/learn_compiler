# Research: sources/llvm-project/mlir/lib/Conversion/GPUToLLVMSPV/CMakeLists.txt

## Purpose
This build file defines the `MLIRGPUToLLVMSPV` conversion library, which lowers GPU device operations to LLVM dialect constructs intended for the LLVM SPIR-V backend.

## Important APIs/data structures
The conversion target is declared with `add_mlir_conversion_library`. It compiles `GPUToLLVMSPV.cpp` and depends on generated conversion pass declarations.

## Control flow
CMake creates the library target, registers tablegen pass generation as a dependency, and links the GPU dialect, common GPU runtime transforms, LLVM common conversion, LLVM dialect, and SPIR-V attribute-to-LLVM conversion support.

## Dependencies
Public link dependencies are `MLIRGPUDialect`, `MLIRGPUToGPURuntimeTransforms`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, and `MLIRSPIRVAttrToLLVMConversion`. These match the implementation's use of GPU ops, common lowering patterns, LLVM dialect IR, and SPIR-V/OpenCL address-space mapping.

## Integration points
This library is consumed by tools or pipelines that run the `convert-gpu-ops-to-llvm-spv-ops` pass or call `populateGpuToLLVMSPVConversionPatterns`.

## Risks
Missing the common GPU transforms link would break reuse of `GPUFuncOpLowering`, `GPUReturnOpLowering`, and printf lowering. Missing SPIR-V attribute conversion support would break OpenCL/SPIR-V address-space mapping.

## Test/build signals
A successful build verifies that the LLVM-SPV lowering pass compiles and links against common GPU lowering and SPIR-V attribute conversion utilities.
