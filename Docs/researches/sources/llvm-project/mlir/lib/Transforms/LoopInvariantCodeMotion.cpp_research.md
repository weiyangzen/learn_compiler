# Research: sources/llvm-project/mlir/lib/Transforms/LoopInvariantCodeMotion.cpp

## Purpose
This file implements pass wrappers for loop invariant code motion and loop invariant subset hoisting.

## Important APIs/data structures
`LoopInvariantCodeMotion` derives from generated `LoopInvariantCodeMotionPassBase`; `LoopInvariantSubsetHoisting` derives from generated `LoopInvariantSubsetHoistingPassBase`. They use `LoopLikeOpInterface`, `moveLoopInvariantCode`, `hoistLoopInvariantSubsets`, and `IRRewriter`.

## Control Flow
Both passes walk loop-like operations in the current operation. LICM calls `moveLoopInvariantCode` for each loop-like op. Subset hoisting creates an `IRRewriter` and calls `hoistLoopInvariantSubsets`, ignoring the returned failure/success value.

## Dependencies
It depends on pattern rewriter support, loop-like interfaces, loop invariant code motion utilities, and generated pass declarations.

## Integration Points
Loop operations participate by implementing `LoopLikeOpInterface`. The actual transformation legality and movement behavior lives in `LoopInvariantCodeMotionUtils.h`.

## Risks
The walk order is intended to process innermost loops first; changes in walk semantics could affect hoisting opportunities. The subset hoisting pass ignores utility failure, so failure is treated as best-effort rather than pass failure.

## Test/build signals
Tests should cover invariant op movement, nested loops, subset hoisting behavior, and loop-like interface coverage. Build requires `MLIRLoopLikeInterface` and transform utility linkage.
