# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineParallelize.cpp

## Purpose
This file implements a pass that converts parallelizable affine loop nests from `affine.for` to one-dimensional `affine.parallel` operations. It supports optional reduction parallelization and limits the number of nested parallel operations.

## Important APIs/data structures
`AffineParallelize` derives from `AffineParallelizeBase`. `ParallelizationCandidate` stores an `AffineForOp` and its detected `LoopReduction` descriptors. The pass uses `isLoopParallel` to test legality and collect reductions, and `affineParallelize` to perform the conversion.

## Control Flow
`runOnOperation` walks the function in preorder so outer loops are considered first. For each `AffineForOp`, it calls `isLoopParallel`, optionally passing a reduction vector when `parallelReductions` is enabled. It then iterates the candidate list, counts parent `AffineParallelOp`s until an affine scope boundary, and parallelizes the candidate only if the count is below `maxNested`. Failures from `affineParallelize` are debug-logged but do not fail the pass.

## Dependencies
The pass depends on affine dependence/loop analysis, affine structures, affine loop utilities, affine IR and utils, func ops, and LLVM debug support. It includes generated pass definitions from `Passes.h.inc`.

## Integration Points
The pass is a `func::FuncOp` transform suitable after canonicalization or dependence-friendly affine simplification. It integrates with reduction analysis through `LoopReduction` and with downstream lowering paths that handle `affine.parallel`.

## Risks
Parallelization correctness depends on `isLoopParallel` and reduction detection. The nested parallel limit is based on existing parent `AffineParallelOp`s, not future transformations. Because failures are only debug-logged, a pipeline may silently leave some loops sequential. The pass creates one-dimensional `affine.parallel`, so multidimensional parallel structure may not be preserved.

## Test/build signals
Tests should cover independent loops, dependence-blocked loops, reductions with `parallelReductions` enabled/disabled, `maxNested` behavior, and preorder outer-loop handling. Build signals require affine analysis, loop utils, and affine parallel conversion support.
