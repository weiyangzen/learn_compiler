# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/LoopUnroll.cpp

## Purpose
This file implements the affine loop unrolling pass. It can fully unroll loops, unroll innermost affine loops by a factor, unroll up to a factor, or use a callback to choose per-loop factors.

## Important APIs/data structures
`LoopUnroll` derives from `AffineLoopUnrollBase` and stores an optional `std::function<unsigned(AffineForOp)> getUnrollFactor`. Important helpers are `isInnermostAffineForOp`, `gatherInnermostLoops`, and `runOnAffineForOp`. It delegates actual IR transformation to `loopUnrollFull`, `loopUnrollByFactor`, and `loopUnrollUpToFactor`.

## Control Flow
`runOnOperation` first validates that `unrollFactor` is positive or `-1`. External functions are skipped. If full unroll mode and a threshold are set, it gathers all affine loops with static trip count at or below the threshold and fully unrolls them. Otherwise it repeatedly gathers innermost loops for `numRepetitions` or indefinitely when a factor callback is provided, unrolls each gathered loop, and stops early if no loop changed. `runOnAffineForOp` chooses callback factor, full unroll, unroll-up-to-factor, or fixed-factor unrolling in that order.

## Dependencies
The pass depends on affine loop analysis for trip counts, affine IR, affine loop utilities for the unrolling transformations, generated pass declarations, and function interfaces.

## Integration Points
`createLoopUnrollPass` exposes an `InterfacePass<FunctionOpInterface>` so it can run on function-like operations. The optional callback makes this pass reusable by higher-level heuristics that want custom per-loop factors.

## Risks
The file notes that the pass is largely a test pass and should potentially live outside dialect transforms. Full unroll threshold mode walks in an order intended to avoid deleting outer/inner loops prematurely, but aggressive unrolling can still grow IR substantially. Invalid factor configuration signals pass failure.

## Test/build signals
Tests should cover invalid factor diagnostics, fixed-factor unroll, unroll-up-to-factor, full unroll by threshold, callback-driven repeated unroll, external function skip, and innermost-loop gathering after each repetition. Build signals require affine loop utility support.
