# Research: sources/llvm-project/mlir/lib/Conversion/GPUToSPIRV/CMakeLists.txt

## Purpose
This CMake file builds the `MLIRGPUToSPIRV` conversion library for lowering GPU dialect IR to SPIR-V dialect IR.

## Important APIs/data structures
The library compiles `GPUToSPIRV.cpp`, `GPUToSPIRVPass.cpp`, and `WmmaOpsToSPIRV.cpp`. It depends on generated conversion pass headers through `MLIRConversionPassIncGen`.

## Control Flow
CMake groups the pattern implementation, pass implementation, and WMMA cooperative matrix lowering into one conversion library. Public link libraries provide all dependent dialects and conversion pattern libraries.

## Dependencies
Public dependencies include arith-to-SPIRV, func-to-SPIRV, SCF-to-SPIRV, vector-to-SPIRV, SPIR-V dialect/conversion, GPU dialect, IR, pass, support, and transforms.

## Integration Points
The built library exports the GPU-to-SPIRV pass factory and pattern population functions used by conversion pipelines and tools such as `mlir-opt`.

## Risks
Omitting dependent conversion libraries would make `GPUToSPIRVPass.cpp` fail to link because the pass composes GPU patterns with arith, memref, func, SCF, and vector conversions.

## Test/build signals
Build success of `MLIRGPUToSPIRV` validates compile/link integration. Behavioral signals come from tests that run GPU-to-SPIRV conversion, including cooperative matrix lowering and module cloning behavior.
