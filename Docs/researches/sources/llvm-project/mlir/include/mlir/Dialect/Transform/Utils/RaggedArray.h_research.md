# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Utils/RaggedArray.h

## Purpose
Implements a compact ragged two-dimensional array helper used for transform result and extra mapping storage.

## Important APIs/data structures
`RaggedArray<T>` stores row metadata in `slices` and all row elements in contiguous `storage`. It provides row access, const/mutable iterators, `reserve`, `push_back`, `replace`, `appendEmptyRows`, and `removeFront`.

## Control flow
Rows are appended by copying ranges into dense storage and recording offset/length pairs. `replace` erases the old row segment, updates subsequent offsets, and appends the replacement elements. Empty rows are represented by offset `size_t(-1)`.

## Dependencies
Depends on MLIR support aliases, LLVM `STLExtras`, `SmallVector`, and iterator support.

## Integration points
Used by `TransformResults` for per-result operation/param/value lists and by `TransformState` for top-level extra mapped values and explicit transform bindings.

## Risks
`replace` invalidates iterators and references for the replaced and subsequent rows. Empty arrays and arrays with empty rows have different semantics. Offset maintenance must remain correct after erasing variable-length segments.

## Test/build signals
Unit tests should cover append, replace with shorter/longer rows, empty rows, iteration, `removeFront`, and reference invalidation expectations.
