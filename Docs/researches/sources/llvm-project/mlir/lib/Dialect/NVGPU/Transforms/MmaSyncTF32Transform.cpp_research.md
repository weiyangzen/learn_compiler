# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Transforms/MmaSyncTF32Transform.cpp

## Purpose
This file provides a rewrite pattern that marks eligible f32 `nvgpu.mma.sync` operations for TF32 tensor core lowering. It implements the pattern population API used by NVGPU transform/pass code.

## Important APIs/data structures
- `MmaSyncF32ToTF32Pattern` is an `OpRewritePattern<nvgpu::MmaSyncOp>`.
- `nvgpu::populateMmaSyncF32ToTF32Patterns(RewritePatternSet &, MmaSyncF32Lowering)` exports the pattern.
- `nvgpu::MmaSyncF32Lowering` controls requested precision: TF32 is supported, TF32x3 and unknown precision are rejected.

## Control Flow
The pattern matches `nvgpu.mma.sync`, skips ops that already have the TF32 attribute, and requires matrix A to have f32 element type. It emits errors for unknown precision and for currently unsupported TF32x3. For TF32, it modifies the op in place by setting the `tf32Enabled` unit attribute.

## Dependencies
The implementation depends on NVGPU transform declarations, the NVGPU dialect, vector type inspection, memref and vector dialect headers, and MLIR pattern rewriting.

## Integration Points
Passes or transform ops call `populateMmaSyncF32ToTF32Patterns` to insert this pattern into a rewrite set. Downstream NVGPU-to-NVVM lowering can then observe the `tf32Enabled` attribute and select TF32 MMA behavior.

## Risks
Only matrix A is checked for f32, so this assumes verifier or producer invariants ensure operand type consistency. Erroring from a rewrite pattern for unsupported precision can turn a pattern application into a hard diagnostic rather than a silent non-match. The source comment and filename differ from `OptimizeSharedMemory.cpp` in the banner, which could confuse file-level ownership but not behavior.

## Test/build signals
Tests should cover adding `tf32Enabled` for f32 MMA sync, no-op behavior when already marked, rejection of unknown precision, rejection of TF32x3, and no match on non-f32 matrix A. Build signals come from successful linkage of the pattern population function in `MLIRNVGPUTransforms`.
