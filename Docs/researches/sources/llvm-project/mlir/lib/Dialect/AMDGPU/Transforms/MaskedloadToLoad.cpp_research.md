# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/Transforms/MaskedloadToLoad.cpp

## Purpose
Lowers selected `vector.maskedload` and `vector.maskedstore` operations to ordinary vector loads/stores plus selects or `scf.if` control flow, with special handling for AMDGPU fat raw buffer address space.

## Important APIs/data structures
Entry points are `populateAmdgpuMaskedloadToLoadPatterns` and `AmdgpuMaskedloadToLoadPass::runOnOperation`. Patterns include `MaskedLoadLowering`, `FullMaskedLoadToConditionalLoad`, and `FullMaskedStoreToConditionalStore`. Helper APIs include `hasBufferAddressSpace`, `createVectorLoadForMaskedLoad`, and `matchFullMask`.

## Control Flow
The pass greedily applies rewrite patterns. For fat raw buffer loads, a broadcast scalar mask can become a vector load plus select. Otherwise, the pattern computes linearized memref metadata and emits an `scf.if` that falls back to a marked cloned masked load only when the access is both out-of-bounds and not word-aligned. Non-buffer full masks lower to conditional load/store control flow.

## Dependencies
Depends on AMDGPU dialect, Arith, MemRef, MemRef utilities, SCF, Vector, vector transforms, pattern matching, and greedy rewrite driver.

## Integration Points
Integrates with memref strided metadata and linearization utilities. The marker attribute `amdgpu.buffer_maskedload_needs_mask` prevents recursive rewriting of fallback masked loads.

## Risks
The boundary condition around fat buffer loads is hardware-sensitive: buffer loads can return inconsistent zeros when crossing a word-aligned boundary. Incorrect linearized size/offset computation can turn masked accesses into unsafe loads. Marker attributes must be removed or handled by later lowering stages.

## Test/build signals
Tests should cover fat raw buffer fast path, fallback `scf.if` path, non-buffer conditional load/store paths, broadcast-mask matching, marker recursion prevention, and edge cases for element bit widths and word alignment.
