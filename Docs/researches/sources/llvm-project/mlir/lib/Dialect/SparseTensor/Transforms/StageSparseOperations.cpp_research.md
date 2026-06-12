# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/StageSparseOperations.cpp

## Purpose
This file provides rewrite patterns that stage high-level sparse operations before lower-level sparse conversion. It finalizes escaping sparse allocations and delegates unordered sparse operations that require sorting to their operation-specific staging hooks.

## Important APIs/data structures
The exported API is `mlir::populateStageSparseOperationsPatterns`.

The two pattern templates are `GuardSparseAlloc`, which rewrites selected `bufferization.alloc_tensor` sparse allocations, and `StageUnorderedSparseOps<StageWithSortOp>`, which applies to `ConvertOp` and `ConcatenateOp`. The important operation interface is `StageWithSortSparseOp::stageWithSort`, which may produce a temporary tensor buffer to deallocate.

## Control Flow
`GuardSparseAlloc` matches only sparse `bufferization.alloc_tensor` results whose uses are all direct escapes through `func.return`, `func.call`, or `func.call_indirect`. It inserts `sparse_tensor.load` immediately after the allocation with `hasInserts=true` and replaces all allocation uses except the new load, forcing the empty sparse tensor to be finalized before escaping.

`StageUnorderedSparseOps` casts the matched operation to `StageWithSortSparseOp`, calls `stageWithSort`, and emits `bufferization.dealloc_tensor` for a returned temporary buffer when staging succeeds. `populateStageSparseOperationsPatterns` registers both staging patterns.

## Dependencies
The file depends on bufferization IR, func IR, SparseTensor IR, and SparseTensor pass declarations. The implementation relies on sparse tensor ops implementing `StageWithSortSparseOp` behavior for sorting/staging.

## Integration Points
This pattern set is used by `createStageSparseOperationsPass`, which appears in the sparse lowering pipeline before lower-sparse-ops-to-foreach. It protects sparse allocations that would otherwise cross function/call boundaries without finalization and prepares conversion/concatenation operations for subsequent lowering.

## Risks
`GuardSparseAlloc` intentionally handles only obvious allocate-call/return cases and assumes sparse tensor setup does not cross method boundaries. More complex escape paths can remain unguarded. `StageUnorderedSparseOps` performs manual `dealloc_tensor` for temporary buffers, with a TODO to delegate this to buffer deallocation later. Correctness depends on each staged op's `stageWithSort` implementation.

## Test/build signals
Build signals include successful registration of patterns for `ConvertOp` and `ConcatenateOp`. Tests should cover escaping sparse `alloc_tensor`, non-sparse allocations not being rewritten, sparse allocations with non-escape uses not being rewritten, convert/concatenate staging with and without temporary buffers, and proper deallocation emission.
