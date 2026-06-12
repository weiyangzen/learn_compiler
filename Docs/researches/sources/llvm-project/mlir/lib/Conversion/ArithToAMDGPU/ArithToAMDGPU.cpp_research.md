# Research: sources/llvm-project/mlir/lib/Conversion/ArithToAMDGPU/ArithToAMDGPU.cpp

## Purpose
This file implements the Arith-to-AMDGPU conversion pass and reusable pattern population for AMDGPU-specific arithmetic lowering. Its main focus is replacing Arith floating-point conversions with AMDGPU/ROCDL packed intrinsics for fp8, packed f16 round-toward-zero, and gfx950 scaled extend/truncate operations.

## Important APIs/data structures
Key pass entry points are `ArithToAMDGPUConversionPass::runOnOperation` and `arith::populateArithToAMDGPUConversionPatterns`. Pattern classes include `ExtFOnFloat8RewritePattern`, `TruncFToFloat8RewritePattern`, `TruncfToFloat16RewritePattern`, `ScalingExtFRewritePattern`, and `ScalingTruncFRewritePattern`. The implementation uses `amdgpu::Chipset`, `VectorType`, `PatternRewriter`, `arith::{ExtFOp,TruncFOp,ScalingExtFOp,ScalingTruncFOp}`, AMDGPU packed ops, ROCDL `CvtPkRtz`, and vector slicing/insertion ops.

## Control Flow
The pass parses the `chipset` option, derives feature booleans for fp8 conversion and scaled ext/trunc support, populates patterns, then runs `applyPatternsGreedily`. Fp8 extension lowers scalar and vector fp8 inputs through `amdgpu::ExtPackedFp8Op`, flattening multidimensional vectors and processing packed pairs. Fp8 truncation optionally clamps finite values before lowering through `amdgpu::PackedTrunc2xFp8Op`, processing up to four fp8 elements per packed result. Packed f16 truncation lowers f32-to-f16 through `ROCDL::CvtPkRtz`. Scaled conversions derive broadcast block ratios from the original scale value, tile vectors into blocks, use packed scaled AMDGPU ops, and reinsert shaped results.

## Dependencies
The file depends on Arith, AMDGPU dialect and chipset utilities, LLVM/ROCDL dialects, Vector dialect transforms and utilities, indexing utilities, pattern rewriting, pass generation, and greedy rewrite infrastructure. It also relies on pass definitions emitted from `mlir/Conversion/Passes.h.inc`.

## Integration Points
External users call `arith::populateArithToAMDGPUConversionPatterns` from pipelines that already know target chipset capabilities. The pass integrates as `ArithToAMDGPUConversionPassBase` and is controlled by options such as chipset, fp8 saturation, packed f16 RTZ allowance, and scaled ext/trunc support. It is intended to run before lower-level AMDGPU/ROCDL/LLVM lowering consumes the generated dialect operations.

## Risks
Unsupported chipsets or malformed chipset strings fail the pass. Scalable vectors are rejected. Fp8 support is chipset-specific: gfx942 uses FNUZ formats while OCP fp8 support uses FN/E5M2 formats. Saturating fp8 truncation intentionally rejects conversion between 8-bit floats. Vector flattening, odd element counts, zero-dimensional vectors, and broadcast-derived block ratios are correctness-sensitive. The scaled paths contain assertions that assume scale broadcasts/splats are shape-compatible.

## Test/build signals
Build coverage comes through the `MLIRArithToAMDGPU` conversion library. Useful tests should run `mlir-opt` pipelines for gfx942, OCP fp8 chipsets, gfx950 scaled operations, scalar/vector fp8 ext/trunc, odd vector lengths, multidimensional vectors, zero-dimensional vectors, invalid chipset diagnostics, saturation behavior, and packed f16 RTZ lowering.
