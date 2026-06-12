# Research: sources/llvm-project/mlir/lib/Conversion/GPUToROCDL/LowerGpuOpsToROCDLOps.cpp

## Purpose
This file implements the device-side GPU-to-ROCDL lowering pass. It converts GPU dialect operations, GPU functions, subgroup operations, barriers, printf, dynamic shared memory, math, and related AMDGPU operations into LLVM/ROCDL dialect IR suitable for AMDGPU code generation.

## Important APIs/data structures
Important entry points are `configureGpuToROCDLConversionLegality`, `populateGpuToROCDLConversionPatterns`, and `LowerGpuOpsToROCDLOpsPass`. Key patterns include `GPUDimOpToOcklCall`, `GPULaneIdOpToROCDL`, `GPUSubgroupSizeOpToROCDL`, `GPUSubgroupIdOpToROCDL`, `GPUSubgroupBroadcastOpToROCDL`, `GPUBallotOpToROCDL`, `GPUShuffleOpLowering`, `GPUBarrierOpLowering`, and `GPUInitializeNamedBarrierOpLowering`.

## Control Flow
The pass ensures an AMDGCN data layout, requests C wrappers on `func.func`, parses the chipset, configures `LowerToLLVMOptions`, optionally validates bare-pointer calling convention, applies GPU in-dialect rewrites greedily, configures an `LLVMTypeConverter`, collects conversion patterns from loaded dialect interfaces, adds AMDGPU/ROCDL/GPU-specific patterns, configures legality, and applies partial conversion. After conversion, it rewrites known workgroup-size attributes for ROCDL metadata.

## Dependencies
It depends on LLVM common conversion infrastructure, GPU common lowering helpers, AMDGPU-to-ROCDL, math-to-ROCDL, arith transforms, ROCDL/LLVM dialects, and GPU/AMDGPU dialect definitions.

## Integration Points
The pass is generated from `Passes.h.inc` as `ConvertGpuOpsToROCDLOps`. It uses `ConvertToLLVMPatternInterface` to compose lowerings from other loaded dialects and exposes conversion pattern population APIs for other pipelines.

## Risks
Barrier semantics are chipset-sensitive: named barriers require gfx12+, cluster barriers require gfx1250+. Bare-pointer calling convention rejects dynamic or non-identity memrefs. OCKL dimension calls and range metadata depend on known dimension discovery. Unsupported math ops remain illegal unless handled by ROCDL/math patterns.

## Test/build signals
Strong tests should cover HIP/OpenCL printf paths, lane/shuffle/broadcast/ballot, subgroup id across chipsets, named and cluster barrier failures, data layout setup, bare-pointer rejection, and successful partial conversion with loaded dialect interfaces.
