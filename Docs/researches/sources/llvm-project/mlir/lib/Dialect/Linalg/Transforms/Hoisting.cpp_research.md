# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Hoisting.cpp

## Purpose
This file implements hoisting utilities for vector operations around loops in Linalg-generated code. It hoists redundant vector extract/broadcast patterns and vector transfer reads/writes out of loops when legality conditions prove the transformation preserves behavior.

## Important APIs/data structures
Public APIs are `mlir::linalg::hoistRedundantVectorBroadcasts(RewriterBase &, Operation *)` and `mlir::linalg::hoistRedundantVectorTransfers(Operation *, bool verifyNonZeroTrip)`.

Helper `replaceWithDifferentYield` rebuilds an `scf.for` with one init/yield value replaced. `noAliasingUseInLoop` checks whether a transfer read source has no side-effecting aliasing use in a loop, walking through `ViewLikeOpInterface` users. The transfer hoister uses `LoopLikeOpInterface`, `ValueBoundsConstraintSet`, forward slice analysis, dominance, and vector disjoint-transfer checks.

## Control Flow
Broadcast hoisting repeatedly runs loop-invariant code motion, then looks for a `vector.extract` from a loop iter_arg whose yielded value is a matching single-use `vector.broadcast`. It moves the extract before the loop, moves the broadcast after, rebuilds the loop to carry the extracted scalar/vector value, and restarts the walk.

Transfer hoisting also starts with loop-invariant code motion. If requested, it computes a set of loops proven to have nonzero trip count using value bounds. It then finds memref `vector.transfer_read` ops inside `scf.for` or `affine.for`. Singleton reads can be moved out if no aliasing use remains in the loop. Read/write pairs are hoisted when indices, vector type, permutation map, dominance, and aliasing/disjointness checks pass. The loop is rewritten with an additional yielded value that carries the updated vector to the hoisted write.

## Dependencies
The file depends on Linalg hoisting and transform declarations, slice analysis, affine analysis/IR/utils, SCF IR/utils, vector IR/utils, dominance, loop-invariant code motion, and LLVM debug support.

## Integration Points
These utilities run after vectorization or Linalg lowering has introduced vector transfer and broadcast patterns inside loops. They are not pass definitions here; callers provide the root operation or rewriter. The transfer hoister supports both SCF and affine loops for candidate parents.

## Risks
Aliasing analysis is approximate and intentionally conservative, especially around view-like operations and `memref.assume_alignment`. Hoisting from zero-trip loops is unsafe unless `verifyNonZeroTrip` proves otherwise. The code rewrites loops and interrupts/restarts walks because loop replacement invalidates traversal state. Unknown memref uses block transfer hoisting.

## Test/build signals
Tests should cover extract/broadcast iter_arg hoisting, singleton transfer-read hoisting, read/write pair hoisting with additional yields, disjoint transfer accesses, nonzero-trip verification, and assume-alignment handling. Negative tests should include dynamic extract positions defined in-loop, mismatched transfer properties, aliasing writes, unknown memref users, and possibly-zero-trip loops.
