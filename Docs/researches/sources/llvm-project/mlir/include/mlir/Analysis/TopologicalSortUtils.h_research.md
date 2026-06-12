# Research: sources/llvm-project/mlir/include/mlir/Analysis/TopologicalSortUtils.h

## Purpose
This header declares utilities for topologically sorting MLIR operations and blocks. The primary goal is to put producers before users for readability, analysis efficiency, and SSA dominance repair after transformations.

## Important APIs/Data Structures
`sortTopologically(Block *, iterator_range<Block::iterator>, function_ref<bool(Value, Operation *)>)` stably sorts a range of operations inside a block. An optional `isOperandReady` callback can virtually mark selected operand dependencies as ready and thereby break cycles early.

`sortTopologically(Block *, function_ref<...>)` sorts a whole block, excluding the terminator when present. `computeTopologicalSorting(MutableArrayRef<Operation *>, function_ref<...>)` computes a non-stable topological ordering for an array of operations. `getBlocksSortedByDominance(Region &)` returns blocks ordered by dominance. `topologicalSort(const SetVector<Operation *> &)` sorts operations while considering region semantics and does not support multisets.

## Control Flow
The sort schedules operations so that users appear after producers whenever possible. It considers nested regions and implicit captures when ordering top-level operations but does not recursively sort nested region contents. If cycles remain, cyclic operations are moved to the end in order; when all remaining operations are cyclic, the algorithm breaks the cycle by marking the first encountered operation ready.

The optional readiness callback is consulted for top-level operations with uses at or below those operations. Returning true treats that value-use dependency as schedulable and can control how cycles are broken.

## Dependencies
The header includes `mlir/IR/Block.h` and uses MLIR `Block`, `Region`, `Operation`, `Value`, `SetVector`, `MutableArrayRef`, `iterator_range`, and `function_ref`.

## Integration Points
These functions integrate with transformation passes that produce graph-like or temporarily non-dominance-preserving operation orders. They can be used after rewrites to restore valid or readable order and before analyses that benefit from producer-before-consumer traversal.

## Risks
The range-based block sort mutates operation order and must only be used on valid operations within the specified block. `computeTopologicalSorting` may not reflect the full program when the input set has incomplete/interrupted SSA chains. Cycle handling is deterministic but not semantic; clients with domain-specific cycle-breaking needs should provide `isOperandReady`.

## Test/Build Signals
Tests should cover stable already-sorted blocks, unsorted producer/user chains, operations with nested regions and captures, terminator exclusion, explicit cycle breaking, callback-driven readiness, non-stable array sorting, dominance block ordering, and multiset rejection or assumptions for `topologicalSort`.
