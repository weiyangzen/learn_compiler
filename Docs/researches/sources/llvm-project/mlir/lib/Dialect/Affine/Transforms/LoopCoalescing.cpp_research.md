# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/LoopCoalescing.cpp

## Purpose
This file implements a pass that coalesces perfectly nested loops into single loops. It supports both affine and SCF loop nests.

## Important APIs/data structures
The pass class is `LoopCoalescingPass`, derived from `LoopCoalescingBase`. It calls `coalescePerfectlyNestedSCFForLoops` for `scf::ForOp` and `coalescePerfectlyNestedAffineLoops` for `AffineForOp`.

## Control Flow
`runOnOperation` walks the function in preorder. When it sees an SCF loop, it attempts SCF loop coalescing; when it sees an affine loop, it attempts affine loop coalescing. Return values are ignored, so unsupported or non-perfect nests simply remain unchanged.

## Dependencies
The file depends on affine pass declarations, affine IR, affine loop utilities, func ops, SCF IR, and SCF utility helpers.

## Integration Points
`createLoopCoalescingPass` exposes the pass for `func::FuncOp` pipelines. Because it handles both dialects, it can be used in mixed affine/SCF IR before lower-level conversion or after affine-to-SCF partial transformations.

## Risks
Only perfectly nested loops are transformable by the delegated utilities. Preorder traversal may attempt an outer loop before an inner loop, so utility behavior must tolerate IR changes. Since failures are ignored, lack of coalescing is silent.

## Test/build signals
Tests should include perfect affine nests, perfect SCF nests, imperfect nests, dynamic bounds, and preservation of loop body semantics. Build coverage requires affine and SCF utility linkage.
