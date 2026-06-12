# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/ParallelLoopCollapsing.cpp

## Purpose
This file contains a testing pass for collapsing dimensions of `scf.parallel` loops. It adapts command-line collapsed-index options into the shape expected by the SCF utility `collapseParallelLoops`.

## Important APIs/data structures
- `TestSCFParallelLoopCollapsing` is generated from `TestSCFParallelLoopCollapsingBase`.
- Pass options `clCollapsedIndices0`, `clCollapsedIndices1`, and `clCollapsedIndices2` describe up to three collapsed loop groups.
- `llvm::SmallSet` validates that requested dimensions form a dense `[0, N)` set.
- `collapseParallelLoops(rewriter, op, combinedLoops)` performs the actual transformation.

## Control Flow
The pass collects non-empty collapsed-index option groups in order, rejecting gaps such as specifying group 1 without group 0. It rejects an empty configuration because the pass is only for explicit testing. It flattens all indices and verifies they cover a dense range ending at the maximum index. Then it walks `scf.parallel` ops, emits an op error if the configured rank does not match the loop rank, and otherwise calls `collapseParallelLoops`.

## Dependencies
The file depends on generated SCF pass declarations, affine ops through the collapsing utility, SCF IR, SCF utils, `llvm::SmallSet`, and LLVM debug support.

## Integration Points
The pass factory `createTestSCFParallelLoopCollapsingPass()` exposes this as a test-only transform. Production users should call the SCF utility directly or use a higher-level pass that decides legal collapse groups.

## Risks
This pass is intentionally limited and option-driven. It does not discover collapse opportunities, and it applies the same requested collapse to every matching-rank parallel loop. It emits errors for mismatched ranks during the walk but does not automatically stop after each op error unless pass failure was already signaled for option validation.

## Test/build signals
Tests should validate option parsing, rejection of missing lower-numbered groups, rejection of non-dense index sets, rank mismatch diagnostics, and successful collapse for configured loops. Build coverage requires SCF utility linkage and generated test pass definitions.
