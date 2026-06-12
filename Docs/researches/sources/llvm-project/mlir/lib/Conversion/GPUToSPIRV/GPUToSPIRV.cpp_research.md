# Research: sources/llvm-project/mlir/lib/Conversion/GPUToSPIRV/GPUToSPIRV.cpp

## Purpose
This file defines conversion patterns from GPU dialect operations to SPIR-V dialect operations. It handles launch configuration builtins, GPU modules/functions/returns, barriers, subgroup collectives, reductions, and `gpu.printf`.

## Important APIs/data structures
Important patterns include `LaunchConfigConversion`, `SingleDimLaunchConfigConversion`, `WorkGroupSizeConversion`, `GPUFuncOpConversion`, `GPUModuleConversion`, `GPUReturnOpConversion`, `GPUBarrierConversion`, `GPUInitializeNamedBarrierConversion`, `GPUShuffleConversion`, `GPURotateConversion`, `GPUSubgroupBroadcastConversion`, `GPUBallotConversion`, `GPUAllReduceConversion`, `GPUSubgroupReduceConversion`, and `GPUPrintfConversion`. Public entry points are `populateGPUToSPIRVPatterns` and `populateGPUNamedBarrierToSPIRVTypeConversion`.

## Control Flow
Launch config ops load SPIR-V builtin variables and extract dimensions. GPU modules become `spirv.module` ops with target environment preservation. Kernel `gpu.func` ops become SPIR-V entry functions after ABI checks and signature conversion. Barriers map GPU scopes to SPIR-V control or named barriers. Shuffle, rotate, broadcast, ballot, and reduce patterns map GPU subgroup semantics to SPIR-V group operations. Printf materializes format strings as spec constants and globals, then emits `spirv.CLPrintfOp`.

## Dependencies
It depends on GPU dialect, SPIR-V dialect/conversion/target ABI utilities, MLIR matchers, and dialect conversion infrastructure.

## Integration Points
`GPUToSPIRVPass.cpp` calls `populateGPUToSPIRVPatterns` during full conversion. The named barrier type conversion is registered on `SPIRVTypeConverter`.

## Risks
SPIR-V target environment drives legality, addressing model, builtins, subgroup size, and ABI requirements. Cluster barriers are unsupported. Shuffle width must match target subgroup size. Reductions only support attribute-form reductions and selected scalar element types.

## Test/build signals
Tests should cover Vulkan versus OpenCL builtin typing, missing ABI diagnostics, module target preservation, subgroup operations, `gpu.printf` global generation, named barriers, and unsupported reduction/shuffle cases.
