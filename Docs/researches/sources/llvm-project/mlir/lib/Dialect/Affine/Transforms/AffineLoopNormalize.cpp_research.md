# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineLoopNormalize.cpp

## Purpose
This file implements a small pass that normalizes affine loop-like operations. It converts affine loop bounds and steps into normalized forms, with optional promotion of single-iteration `affine.for` loops.

## Important APIs/data structures
The only pass class is `AffineLoopNormalizePass`, derived from `AffineLoopNormalizeBase`. It calls `normalizeAffineParallel` for `AffineParallelOp` and `normalizeAffineFor` for `AffineForOp`. The constructor captures the `promoteSingleIter` option from factory construction.

## Control Flow
`runOnOperation` walks all operations in the function. Each `affine.parallel` is normalized so lower bounds become zero and steps become one. Each `affine.for` is normalized through `normalizeAffineFor`; the returned result is intentionally ignored because the pass treats failure or no-op cases as non-fatal. Single-iteration promotion is controlled by the pass option.

## Dependencies
The file depends on affine pass declarations, affine IR operation classes, affine utility normalization helpers, and func ops. Generated pass declarations come from `Passes.h.inc`.

## Integration Points
`createAffineLoopNormalizePass(bool promoteSingleIter)` constructs a `func::FuncOp` pass for affine pipelines. Normalization is useful before tiling, fusion, parallelization, or lowering because those passes often benefit from canonical lower bounds and unit steps.

## Risks
The implementation does not signal pass failure and may skip ops already normalized or not supported by the utility helpers. Changes to loop IV semantics must preserve all affine users through the utility implementation. Promoting single-iteration loops can expose or erase operations in ways that affect later pass expectations.

## Test/build signals
Tests should check `affine.for` and `affine.parallel` lower-bound and step normalization, optional single-iteration promotion, dynamic bounds, and no-op behavior for already normalized loops. Build coverage is mainly affine IR and affine utils linkage.
