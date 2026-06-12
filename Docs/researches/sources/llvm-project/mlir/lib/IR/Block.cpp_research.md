# Research: sources/llvm-project/mlir/lib/IR/Block.cpp

## Purpose

`Block.cpp` implements MLIR `Block` ownership, argument management, operation ordering, terminator/successor/predecessor helpers, reachability, splitting, and range adapters for block successors.

## Important APIs/data structures

- `Block` stores operations, block arguments, and a parent-region pointer packed with an operation-order-valid bit.
- Parent/linkage APIs include `getParent`, `getParentOp`, `isEntryBlock`, `insertBefore`, `insertAfter`, `moveBefore`, and `erase`.
- Lifetime APIs include destructor, `dropAllReferences`, and `dropAllDefinedValueUses`.
- Operation-order APIs include `isOpOrderValid`, `invalidateOpOrder`, `verifyOpOrder`, and `recomputeOpOrder`.
- Argument APIs include `addArgument(s)`, `insertArgument`, `eraseArgument(s)`, and `getArgumentTypes`.
- Terminator/control-flow APIs include `getTerminator`, `mightHaveTerminator`, `without_terminator_impl`, successor access, predecessor queries, `splitBlock`, and `isReachable`.
- `PredecessorIterator`, `SuccessorRange`, and `BlockRange` adapt block operands and raw block pointers into traversal ranges.

## Control Flow

Block insertion asserts that detached blocks are inserted only relative to parented blocks. Moving splices the current block from one region list into another. Destruction verifies operation ordering is not invalid in an unexpected way, clears operations, and destroys block arguments.

Argument insertion creates a `BlockArgument`, inserts it, then renumbers later arguments; erasure destroys removed arguments and compacts/renumbers survivors. The predicate-based erasure path avoids reapplying the predicate to the first deleted argument and shifts live arguments in place.

Successor queries defer to the terminator operation's block operands. Predecessor queries walk use lists and distinguish exactly one predecessor edge from a unique predecessor block across multiple edges. `isReachable` performs a worklist traversal through successors while using the `except` set as both exclusion and visited state.

## Dependencies

This file includes `mlir/IR/Block.h`, `mlir/IR/Builders.h`, and `mlir/IR/Operation.h`. It depends on MLIR `Region`, intrusive operation/block lists, `BlockArgument`, `BlockOperand`, operation traits, and LLVM utilities such as `BitVector`, `SmallPtrSet`, and iterator/range helpers.

## Integration Points

Blocks are the CFG and region body container for MLIR operations. Builders create and insert blocks through these APIs; operation printing and verification use block numbers, argument types, predecessors, successors, and terminators. Transformations that split, move, erase, or rewrite blocks depend on argument renumbering and reference dropping to preserve IR invariants.

## Risks

Several APIs assert preconditions rather than reporting errors: detached/parented insertion state, valid argument indices, predecessor-free insertion by iterator, and same-region reachability. `without_terminator_impl` treats unregistered operations conservatively because it cannot prove terminator status. `splitBlock` moves operations but leaves the original block without a terminator, so callers must repair CFG structure. Mutating operation order requires careful invalidation/recomputation.

## Test/build signals

Tests should cover block insertion/move/erase, argument insertion/erasure and renumbering, predecessor versus unique predecessor semantics, reachability with exclusions, terminator elision, split-block behavior, and operation order verification after list mutations.
