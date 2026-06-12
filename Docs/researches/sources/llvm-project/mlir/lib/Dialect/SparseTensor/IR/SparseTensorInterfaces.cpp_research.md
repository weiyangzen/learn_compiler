# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/SparseTensorInterfaces.cpp

## Purpose

`SparseTensorInterfaces.cpp` provides generated sparse tensor interface definitions and implements shared interface behavior for staging sparse operations that require sorting. The concrete hand-written implementation is `stageWithSortImpl`.

## Important APIs/data structures

- The file includes generated interface implementation from `SparseTensorInterfaces.cpp.inc`.
- `sparse_tensor::detail::stageWithSortImpl(StageWithSortSparseOp op, PatternRewriter &rewriter, Value &tmpBufs)` rewrites operations requiring an extra sort through unordered COO, ordered COO, and final destination conversion.
- It uses `SparseTensorType`, `ReorderCOOOp`, `ConvertOp`, and `SparseTensorSortKind::HybridQuickSort`.

## Control Flow

`stageWithSortImpl()` first asks the operation whether it needs an extra sort. If not, it returns failure so callers can take another path. Otherwise, it clones the original operation, changes the clone's result type to unordered COO, inserts a `ReorderCOOOp` to produce ordered COO, and either replaces the original op directly when ordered COO matches the final type or inserts a `ConvertOp` to the final type. When an intermediate buffer remains live, it is returned through `tmpBufs`.

## Dependencies

The file depends on sparse tensor interface declarations, sparse tensor ops, sparse tensor type helpers, and MLIR `PatternRewriter`. It intentionally avoids depending on bufferization deallocation operations.

## Integration Points

Operations implementing the generated `StageWithSortSparseOp` interface can use this helper during sparse tensor rewriting or lowering. The comment explains that deallocation is left to callers or later buffer deallocation because introducing `bufferization::DeallocateTensorOp` here would create an undesirable dialect dependency.

## Risks

The helper mutates a cloned operation's result type in place, so it assumes the operation remains semantically valid with an unordered COO result. It must accurately report `tmpBufs` when the ordered COO is only an intermediate, or later cleanup can miss allocated storage. Sort-kind selection is hard-coded to hybrid quicksort.

## Test/build signals

Relevant signals include rewrite tests for sparse operations that do and do not need sorting, conversion paths where ordered COO is already final, and paths requiring an extra `ConvertOp`. Build signals include generated sparse tensor interface code and users of `StageWithSortSparseOp`.
