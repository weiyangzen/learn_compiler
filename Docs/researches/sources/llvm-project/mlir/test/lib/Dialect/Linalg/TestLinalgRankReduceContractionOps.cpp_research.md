# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/TestLinalgRankReduceContractionOps.cpp

## Purpose
Provides a pass for testing rank-reducing rewrites of Linalg contraction operations.

## Important APIs/Data Structures
- `TestLinalgRankReduceContractionOps` is a FuncOp pass.
- `populateContractionOpRankReducingPatterns` supplies the rewrite set.
- Uses greedy pattern application.

## Control Flow
The pass creates a pattern set, populates contraction rank-reduction patterns, and applies them greedily to the function.

## Dependencies
- Affine IR, Func IR, Linalg transforms, Pass/PassManager, and GreedyPatternRewriteDriver.

## Integration Points
- Registered by `registerTestLinalgRankReduceContractionOps()`.
- Built with the Linalg test passes.

## Risks
- Only contraction ops matched by the population helper are affected.
- Rank reduction can change indexing map spelling even when semantics are preserved.

## Test/Build Signals
Test signal is contraction operations rewritten to lower-rank equivalents.
