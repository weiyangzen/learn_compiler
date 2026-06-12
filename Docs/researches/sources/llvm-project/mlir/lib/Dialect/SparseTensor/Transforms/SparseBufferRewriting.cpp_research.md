# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseBufferRewriting.cpp

## Purpose

This file rewrites sparse tensor primitives with memref operands into lower-level MLIR. It handles dynamic sparse buffer append operations and lowers sparse sort operations by generating private helper functions for insertion sort, quicksort, hybrid quicksort, heapsort, partitioning, binary search, and heap maintenance.

## Important APIs/data structures

- Sort helper name prefixes identify generated private functions for partition, binary search, hybrid quicksort, stable sort, shift-down, heapsort, and quicksort.
- `FuncGeneratorType` describes helper function generator callbacks.
- `getMangledSortHelperFuncName` and `getMangledSortHelperFunc` create type/permutation-specific helper functions once per module.
- `forEachIJPairInXs` and `forEachIJPairInAllBuffers` abstract over coordinate/value buffers when comparing, swapping, or moving tuples.
- `createSwap`, `createInlinedEqCompare`, and `createInlinedLessThan` generate tuple operations over sorted coordinate dimensions.
- Helper generators emit complete MLIR implementations of binary search, partition, heap shift-down, heapsort, stable insertion sort, and quicksort/hybrid quicksort.
- `PushBackRewriter` lowers `PushBackOp`.
- `SortRewriter` lowers `SortOp` through `matchAndRewriteSortOp`.
- `populateSparseBufferRewriting` registers both rewrite patterns.

## Control Flow

`PushBackRewriter` computes the requested new logical size. If the append is not marked inbounds and the new size exceeds memref capacity, it doubles capacity, using a loop for multi-element appends until capacity is sufficient, emits `memref.realloc`, optionally zero-fills the newly allocated tail, and selects either the old or new buffer. It then stores one value or fills a subview for repeated values, and replaces the op with the updated buffer and size.

`SortRewriter` gathers the primary `xy` memref plus optional `ys`, reads the permutation map and `ny`, and calls `matchAndRewriteSortOp`. That function casts static-size memrefs to dynamic one-dimensional memrefs for helper signatures, chooses the requested sorting algorithm, computes hybrid quicksort depth as roughly `2 * log2(n)`, obtains or creates a mangled helper function, and replaces the sparse sort op with a `func.call`.

The helper generators build algorithm bodies in MLIR using SCF loops/branches and memref loads/stores. Comparisons are lexicographic over permuted coordinate fields, swaps move all coordinate and payload buffers together, quicksort partitions around median pivots, hybrid quicksort switches to insertion sort for small ranges and heapsort at depth limit, and stable insertion sort uses binary search plus element shifting.

## Dependencies

- Sparse tensor IR ops `PushBackOp`, `SortOp`, and `SparseTensorSortKind`.
- MemRef dialect for load, store, subview, cast, dim, and realloc.
- SCF dialect for loop and branch generation.
- Linalg fill for repeated append initialization and optional buffer zero fill.
- Arithmetic and math dialects for index arithmetic and count-leading-zeros.
- Function dialect and module symbol lookup for generated helper functions.
- `Utils/CodegenUtils.h` for constants and memref type helpers.

## Integration Points

This pattern population is used in sparse tensor buffer lowering pipelines after sparse tensor primitives have been materialized with memref buffers but before lower-level dialect conversion. Generated private helper functions are inserted near the containing `func::FuncOp` and shared by all compatible sort ops in the module via the mangled name.

## Risks

- Sort helper names encode type and permutation details; any mismatch can cause accidental helper reuse with incompatible operands.
- The algorithms assume one-dimensional dynamic memref helper signatures and cast static buffers to that view.
- Hybrid quicksort depth uses 64-bit arithmetic and `math.ctlz`; edge cases around zero length depend on surrounding loop guards.
- Many helper builders rely on insertion-point discipline inside nested SCF regions; small changes can misplace yields or terminators.
- The push-back rewriter assumes capacity can be doubled from the current memref dimension; zero-capacity buffers would not grow correctly without an external invariant.

## Test/build signals

Tests should check `PushBackOp` lowering for inbounds and reallocating appends, single and repeated append counts, optional initialization, and returned size/buffer values. Sort tests should cover each `SparseTensorSortKind`, coordinate permutations, payload buffers, stable insertion behavior, static-to-dynamic memref casts, generated private helper reuse, and lexicographic ordering of coordinate tuples.
