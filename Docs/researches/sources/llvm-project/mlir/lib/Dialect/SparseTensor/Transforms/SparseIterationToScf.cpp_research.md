# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseIterationToScf.cpp

## Purpose

This file lowers sparse iteration dialect operations to SCF loops and scalar/memref operations. It converts sparse iteration-space and iterator types into one-to-many value tuples, rewrites extraction and value access, and lowers `IterateOp` / `CoIterateOp` to `scf.for`, `scf.while`, `scf.if`, and `scf.yield`.

## Important APIs/data structures

- `SparseIterationTypeConverter` converts `IterSpaceType` and `IteratorType` into flattened field lists.
- `convertLevelType`, `convertIterSpaceType`, and `convertIteratorType` define those one-to-many layouts.
- `SparseIterationSpace` and `SparseIterator` from utility headers encapsulate sparse level buffers, bounds, cursors, and iteration mechanics.
- `genLoopWithIterator` emits either `scf.for` for for-iterable iterators or `scf.while` for cursor-driven iterators.
- `genCoIterateBranchNest` builds nested branch dispatch for coiteration cases.
- Conversion patterns handle `ExtractIterSpaceOp`, `ExtractValOp`, `IterateOp`, and `CoIterateOp`.

## Control Flow

`ExtractIterSpaceOp` is replaced by the flattened values produced by `SparseIterationSpace::toValues`. `ExtractValOp` takes the last iterator cursor position, emits `ToValuesOp`, and loads the tensor value buffer.

`SparseIterateOpConverter` reconstructs a `SparseIterationSpace` from flattened operands, extracts an iterator, applies signature conversion to the loop body, and delegates loop creation to `genLoopWithIterator`. The body is inlined into the generated SCF region with reduction values and iterator cursor values as arguments; `sparse_tensor.yield` is replaced by SCF results.

`SparseCoIterateOpConverter` handles one-dimensional coiteration. It converts every case region, constructs iterators for all input spaces, then emits a loop sequence for each region-defined space set. Multi-iterator cases use `genCoIteration`, nested `scf.if` dispatch, conditional cursor forwarding, and result relinking; single-iterator cases lower through `genLoopWithIterator`.

## Dependencies

- Sparse tensor IR ops and type definitions.
- `Utils/SparseTensorIterator.h` and `Utils/LoopEmitter.h` for iterator construction and coiteration helpers.
- SCF dialect for loop and branch lowering.
- MemRef dialect for value buffer loads.
- Dialect conversion one-to-many adaptors and signature conversion.

## Integration Points

The exported `populateLowerSparseIterationToSCFPatterns` registers canonicalization for `IterateOp` and all lowering patterns. This pass bridges sparse-specific iteration IR to generic SCF so later lowerings can proceed through standard MLIR loop and buffer pipelines.

## Risks

- Batch level rank is asserted to be zero; batch dimensions are not handled.
- `IterateOp` with non-empty coordinate-used level lists is explicitly not implemented.
- `CoIterateOp` asserts one-dimensional space, rejects universal/complement cases, and assumes region cases are already in a suitable order.
- Several unsupported situations are assertions rather than recoverable failures, so malformed or newly extended sparse iteration IR can crash instead of failing conversion.
- Region cloning/inlining relies on immediate manual mapping because dialect conversion replacements are not all visible during the rewrite.

## Test/build signals

Tests should cover one-to-many type conversion, simple dense/compressed iteration lowering to `scf.for` or `scf.while`, value extraction lowering, loop-carried reductions, and coiteration over sparse cases. Expected-failure or no-rewrite tests should cover coordinate-list iteration, complement/universal coiteration cases, batch levels, and non-1D coiteration.
