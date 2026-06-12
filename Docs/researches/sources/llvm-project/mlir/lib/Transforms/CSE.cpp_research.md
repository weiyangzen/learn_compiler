# Research: sources/llvm-project/mlir/lib/Transforms/CSE.cpp

## Purpose
This file implements the pass wrapper for common subexpression elimination. The actual elimination algorithm lives in `mlir/lib/Transforms/Utils/CSE.cpp`, while this file handles pass analysis plumbing and statistics.

## Important APIs/data structures
`CSE` derives from generated `impl::CSEPassBase<CSE>`. It uses `IRRewriter`, `DominanceInfo`, `PostDominanceInfo`, and `eliminateCommonSubExpressions`. It records `numCSE` and `numDCE` statistics through local `int64_t` counters.

## Control Flow
`runOnOperation` gets dominance analysis, calls `eliminateCommonSubExpressions` with output counters and a `changed` flag, copies counts into pass statistics, and preserves analyses based on the result. If nothing changed, all analyses are preserved. If operations were deleted, dominance and post-dominance analyses are explicitly preserved because the pass does not move operations between blocks.

## Dependencies
It depends on generated pass definitions, MLIR dominance analysis, pattern matching/rewriter support, and the CSE utility API declared by `mlir/Transforms/CSE.h`.

## Integration Points
The generated pass factory/registration exposes this wrapper to pipelines. The utility function can also be used independently by other transform drivers such as greedy pattern rewriting.

## Risks
Analysis preservation assumes CSE only deletes redundant operations and does not restructure blocks. If the utility algorithm changes to move operations or alter CFG structure, this preservation logic must be revisited. Statistic assignment uses local counters because the API expects raw integer pointers.

## Test/build signals
Tests should check redundant op elimination, dead op cleanup, statistic behavior, and analysis preservation assumptions through pipelines that reuse dominance. Build signals require the utility CSE API and generated pass declarations.
