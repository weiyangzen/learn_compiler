# Research: sources/llvm-project/mlir/lib/Conversion/MathToROCDL/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRMathToROCDL` conversion library for lowering Math operations to AMD ROCm/ROCDL-compatible calls and ops.

## Important APIs/data structures
The target uses `add_mlir_conversion_library` with `MathToROCDL.cpp`, exports the MathToROCDL include directory, and depends on generated conversion pass definitions.

## Control flow
CMake links LLVM `Core` and publishes dependencies for AMDGPU chipset parsing, GPUCommon function-call lowering, LLVM type conversion, Func/Math/Vector dialects, pass infrastructure, and transform utilities.

## Dependencies
Key dependencies include `MLIRAMDGPUUtils`, `MLIRGPUToGPURuntimeTransforms`, `MLIRLLVMCommonConversion`, `MLIRMathDialect`, `MLIRFuncDialect`, `MLIRVectorDialect`, and related transform utilities.

## Integration points
The target is intended for ROCm GPU lowering pipelines that need OCML calls and ROCDL dialect operations rather than generic math IR.

## Risks
Because chipset-dependent behavior is in the implementation, the `MLIRAMDGPUUtils` dependency is required even when callers do not request a specific chipset. Final linking still needs the ROCm device libraries that provide `__ocml_*` symbols.

## Test/build signals
Build success validates AMDGPU utility and GPUCommon helper availability. Conversion tests should include chipset and no-chipset configurations and verify emitted OCML call names.
