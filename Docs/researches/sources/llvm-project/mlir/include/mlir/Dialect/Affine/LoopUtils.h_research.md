# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/LoopUtils.h

## Purpose
Declares affine loop transformation utilities for unrolling, tiling, interchange, copying, coalescing, mapping to processors, normalization helpers, and invariant-loop counting.

## Important APIs/data structures
Core APIs include `loopUnrollFull`, `loopUnrollByFactor`, unroll-jam variants, perfect-nest discovery, `tilePerfectlyNested`, parametric tiling, interchange/permutation helpers, `AffineCopyOptions`, `CopyGenerateResult`, `generateCopyForMemRegion`, `coalesceLoops`, `mapLoopToProcessorIds`, and `createCanonicalizedAffineForOp`.

## Control flow
Transformations first analyze loop structure/trip counts, then rewrite loop nests or generate copy/DMA prologue/epilogue nests. Some APIs return failure when legality or representability cannot be established.

## Dependencies
Depends on MLIR block/region utilities, loop-like interfaces, func/scf forward declarations, and affine loop/memref-region abstractions.

## Integration points
Used by Affine passes for loop unroll, unroll-jam, tiling, data copy generation, coalescing, and mapping loops to parallel processor IDs.

## Risks
Several utilities assume perfect nesting, normalized loops, constant trip counts, identity memref layouts, or caller-proven legality. `mapLoopToProcessorIds` explicitly performs no legality check.

## Test/build signals
Tests should cover successful and failing unroll factors, tiling with static/parametric sizes, permutation legality, copy generation memory-space options, coalescing representability, and processor-ID mapping rewrite forms.
