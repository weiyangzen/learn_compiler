# Research: sources/llvm-project/mlir/lib/Target/LLVM/ROCDL/Target.cpp

## Purpose
Implements ROCDL GPU target-attribute serialization for `#rocdl.target`, including AMDGPU LLVM IR, ISA, and HSA code object output.

## Important APIs/data structures
`ROCDLTargetAttrImpl`, `registerROCDLTargetInterfaceExternalModels`, `getROCMPath`, `SerializeGPUModuleBase`, `appendStandardLibs`, `handleBitcodeFile`, `handleModulePreLink`, `addControlVariables`, `assembleIsa`, `linkObjectCode`, and `AMDGPUSerializer`.

## Control Flow
Registration attaches the GPU target interface. Serialization validates `gpu.module`, initializes AMDGPU once, translates to LLVM IR, detects needed device libraries from unresolved externals, links ROCm bitcode libraries, adds AMDHSA control variables/module flags, emits ISA for assembly targets, or assembles and links ISA into HSACO for binary targets.

## Dependencies
Depends on GPU and ROCDL dialects, MLIR LLVMIR export, ROCm `amdgcn/bitcode` libraries, `ld.lld` under the ROCm toolkit path, and LLVM AMDGPU MC/codegen components.

## Integration Points
Uses `ModuleToObject` for shared translation/link/optimize steps and `ROCDL/Utils.cpp` metadata extraction when converting binary or higher compilation targets to `gpu::ObjectAttr`.

## Risks
Binary output requires valid ROCm paths and `ld.lld`; missing device libraries fail after remarks. Device library selection is heuristic from unresolved function names. AMDGPU target availability is compile-time gated.

## Test/build signals
Tests should cover offload, assembly, binary, missing ROCm path, missing bitcode library, unavailable AMDGPU backend, and kernel metadata attachment for generated object attributes.
