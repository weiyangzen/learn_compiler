# Research: sources/llvm-project/mlir/lib/Analysis/TopologicalSortUtils.cpp

## Purpose

`TopologicalSortUtils.cpp` implements ordering utilities for MLIR operations and blocks. It can reorder operations in a block, compute a topological order for an operation array, sort blocks by dominance-like reverse postorder, and topologically order an arbitrary `SetVector` of operations across nested regions.

These utilities support analyses and transformations that need deterministic use-before-user ordering while respecting region/block structure.

## Important APIs/data structures

- `sortTopologically(Block *, iterator_range<Block::iterator>, isOperandReady)` mutates a block range in place.
- `sortTopologically(Block *, isOperandReady)` sorts a block excluding its terminator.
- `computeTopologicalSorting(MutableArrayRef<Operation *>, isOperandReady)` reorders an operation pointer array.
- `getBlocksSortedByDominance(Region &)` returns blocks in reverse-postorder traversal chunks.
- `topologicalSort(const SetVector<Operation *> &)` returns a dominance-respecting order across nested IR.
- Internal `isOpReady()` checks whether all operands of an operation and its nested operations are ready.
- Internal `TopoSortHelper` caches ancestor regions/blocks and performs a pre-order IR traversal from the closest common ancestor region.

## Control Flow

`isOpReady()` considers an operand ready if the caller callback says so, if it is a block argument, or if its defining op is not in the unscheduled set and not nested inside an unscheduled parent. It walks nested operations and interrupts if any operand is not ready.

Block sorting builds a set of unscheduled operations. It scans from the next scheduled iterator to the end, moving ready operations before the scheduled frontier. If a full pass schedules nothing, it marks the first unscheduled operation as scheduled anyway and records that not all operations could be topologically sorted, which handles cycles or unsatisfied dependencies.

Array sorting follows the same algorithm but swaps pointers into the scheduled prefix instead of moving operations in IR.

`getBlocksSortedByDominance()` visits each not-yet-seen block with `ReversePostOrderTraversal` and inserts traversal results into a `SetVector`.

`topologicalSort()` uses `TopoSortHelper`. It finds the closest common ancestor region by walking parent regions for each operation and counting shared regions, records ancestor blocks/regions, then traverses from the root region. Regions push dominance-sorted ancestor blocks, blocks push operations in lexical order, operations are inserted when selected and recurse only into relevant subregions.

## Dependencies

- `TopologicalSortUtils.h` declares public APIs.
- MLIR IR classes provide blocks, operations, regions, operands, parent traversal, and operation movement.
- `RegionGraphTraits.h` enables reverse postorder block traversal.
- LLVM `PostOrderIterator`, `SetVector`, `DenseSet`, and `DenseMap` provide graph traversal and deterministic unique sets.

## Integration Points

- `SliceAnalysis.cpp` calls `topologicalSort()` for combined slices.
- Transformation passes can call block-level sorting to repair operation order after moving or cloning operations.
- `isOperandReady` callbacks let dialect-specific analyses treat external values or special operands as ready.
- Nested-region-aware sorting allows operation subsets spanning multiple blocks/regions to be ordered without flattening the IR.

## Risks

- Cycles or unready operands cause the algorithms to force progress and return `false`; callers must check the boolean when a strict topological order matters.
- `isOpReady()` walks nested operations, so large nested regions can make repeated readiness checks expensive.
- Block sorting mutates IR order, while array sorting only mutates the pointer array; callers must choose the correct API.
- `getBlocksSortedByDominance()` uses reverse postorder from each unvisited block, which is dominance-respecting but not a full dominator-tree sort.
- `TopoSortHelper` assumes all operations share a common ancestor region; this is asserted.

## Test/build signals

- Tests should cover simple DAG ordering, cyclic dependencies returning false with deterministic fallback, nested operation operands, callback-ready operands, block terminator exclusion, and array-only sorting.
- Region tests should cover multi-block regions, nested regions, operations from different ancestor blocks, and dominance-ordered block traversal.
- Slice analysis tests indirectly validate `topologicalSort()` output ordering.
