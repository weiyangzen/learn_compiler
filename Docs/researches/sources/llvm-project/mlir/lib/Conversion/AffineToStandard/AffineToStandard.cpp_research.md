# Research: sources/llvm-project/mlir/lib/Conversion/AffineToStandard/AffineToStandard.cpp

## Purpose

This file lowers MLIR affine dialect constructs into lower-level arithmetic, memref, SCF, and vector operations. It converts affine loops, conditionals, affine.apply/min/max, affine memory operations, DMA operations, and affine vector loads/stores into standard dialect equivalents while preserving affine map semantics by expanding maps into arithmetic.

## Important APIs/data structures

- `lowerAffineUpperBound` and `lowerAffineLowerBound` expose helpers that expand affine loop bound maps and reduce multi-result maps with min/max.
- `populateAffineToStdConversionPatterns` registers affine-to-arith/memref/scf rewrite patterns.
- `populateAffineToVectorConversionPatterns` registers vector load/store affine lowering patterns.
- `LowerAffine` is the generated pass implementation from `GEN_PASS_DEF_LOWERAFFINEPASS`.
- Lowering patterns include `AffineForLowering`, `AffineParallelLowering`, `AffineIfLowering`, `AffineApplyLowering`, `AffineLoadLowering`, `AffineStoreLowering`, `AffinePrefetchLowering`, `AffineDmaStartLowering`, `AffineDmaWaitLowering`, `AffineVectorLoadLowering`, `AffineVectorStoreLowering`, `AffineMinLowering`, `AffineMaxLowering`, and `AffineYieldOpLowering`.

## Control Flow

Affine map lowering uses `expandAffineMap` or `expandAffineExpr` to materialize index arithmetic. Multi-result lower/upper bound maps are reduced sequentially with `arith::MaxSIOp` for lower bounds and `arith::MinSIOp` for upper bounds.

`AffineForLowering` creates an `scf::ForOp`, erases its generated body, inlines the original affine region, and replaces affine results with SCF results. `AffineParallelLowering` computes each dimension's bounds and steps, creates `scf::ParallelOp`, moves the region, and rewrites `affine.yield` to `scf.reduce`, including identity values and reduction bodies when reductions are present. `AffineIfLowering` expands integer-set constraints into comparisons against zero, combines them with `arith::AndIOp`, creates `scf::IfOp`, and inlines then/else regions.

Memory and vector operations expand their affine index maps and replace the source operations with `memref.load`, `memref.store`, `memref.prefetch`, `memref.dma_start`, `memref.dma_wait`, `vector.load`, or `vector.store`. The pass registers these patterns, affine index expansion patterns, marks arith/memref/scf/vector dialects legal, and applies partial conversion.

## Dependencies

This file depends on the Affine dialect, affine transforms and utilities for map expansion, MemRef, SCF, Vector, Arith operations via included utilities, MLIR integer-set support, and dialect conversion infrastructure.

## Integration Points

The public population functions allow other conversion pipelines to reuse only the affine-to-standard or affine-to-vector pattern subsets. The `LowerAffine` pass is a pipeline-level entry point generated from conversion pass definitions. The output dialects are typical inputs for later lowering stages such as SCF-to-CF, MemRef-to-LLVM, and Vector lowering.

## Risks

- Sequential min/max reduction is intentionally not a tree reduction; later optimizations may depend on recognizing this shape.
- Region inlining must preserve terminators and loop-carried values; mistakes affect loop semantics and reductions.
- Integer-set lowering computes all constraints without short-circuiting, so side effects are not a concern but IR size and expression expansion can grow.
- Unsupported affine expression expansion returns failure and leaves ops unconverted, causing pass failure under partial conversion.

## Test/build signals

The build target is `MLIRAffineToStandard`. Tests should run the lower-affine pass over affine.for, affine.parallel with and without reductions, affine.if integer sets, affine.apply/min/max, affine load/store/prefetch, DMA ops, and affine vector transfer-like ops. FileCheck should verify SCF, memref, vector, and arith replacements plus failure behavior for unexpandable affine expressions.
