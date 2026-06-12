# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/PromoteShuffleToAMDGPU.cpp

## Purpose
Adds rewrite patterns that promote suitable `gpu.shuffle` operations to specialized AMDGPU cross-lane intrinsics.

## Important APIs/data structures
Patterns are `PromoteShuffleToSwizzlePattern` and `PromoteShuffleToPermlanePattern`, registered by `populateGpuPromoteShuffleToAMDGPUPatterns`. They emit `amdgpu::SwizzleBitModeOp`, `amdgpu::PermlaneSwapOp`, and constant `i1` validity values.

## Control Flow
Both patterns require XOR shuffle mode, width 64, and constant offsets. Swizzle accepts offsets in `[0, 31]`; permlane accepts offsets 16 or 32 and is registered only for chipsets at least gfx950 with higher benefit.

## Dependencies
Depends on AMDGPU dialect ops, AMDGPU chipset utilities, GPU shuffle ops, Arith constants, pattern rewriting, and optional chipset configuration.

## Integration Points
Used in AMDGPU-oriented lowering pipelines before generic GPU shuffles are lowered. It improves target-specific codegen when exact mode/width/offset constraints are met.

## Risks
The diagnostic string for the permlane offset says "15 or 31" while the code accepts 16 or 32. The rewrite assumes valid lane semantics for width 64 and constant validity.

## Test/build signals
Tests should cover swizzle and permlane matches, non-XOR rejection, width rejection, constant-offset rejection, chipset gating, pattern benefit ordering, and the permlane diagnostic mismatch.
