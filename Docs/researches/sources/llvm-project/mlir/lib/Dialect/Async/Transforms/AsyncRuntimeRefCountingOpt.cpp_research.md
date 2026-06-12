# Research: sources/llvm-project/mlir/lib/Dialect/Async/Transforms/AsyncRuntimeRefCountingOpt.cpp

## Purpose

`AsyncRuntimeRefCountingOpt.cpp` removes cancellable pairs of Async runtime `add_ref` and `drop_ref` operations for the same ref-counted value. It is a cleanup pass for reference-counting IR produced by Async runtime lowering and ref-count insertion.

## Important APIs/data structures

- `AsyncRuntimeRefCountingOptPass` is the generated pass implementation.
- `optimizeReferenceCounting(Value value, SmallDenseMap<Operation *, Operation *> &cancellable)` analyzes one ref-counted value and records removable add/drop pairs.
- `BlockUsersInfo` groups sorted `RuntimeAddRefOp`s, `RuntimeDropRefOp`s, and all relevant users per block.
- The `cancellable` map stores `drop_ref` operations mapped to their matching `add_ref` operations for delayed erasure.

## Control Flow

For each ref-counted block argument and operation result, the pass gathers all users in the value's defining region. If a use is inside a nested region, it also records ancestor operations up to the defining region so ordering within the outer block is preserved. Per block, it sorts add refs, drop refs, and users by block order.

The optimizer searches for matching-count `add_ref`/`drop_ref` pairs where the drop comes after the add. It avoids cancellation when a function call user appears before a later non-function-call user between the pair, because the function call may consume ownership and later direct use still needs the retained reference. Cancellable pairs are recorded first and erased after all walks complete to keep iterators valid.

## Dependencies

The file depends on Async pass definitions and IR, Func call ops, LLVM debug support, and MLIR walking over blocks and operations. It uses `isRefCounted`, `RuntimeAddRefOp`, and `RuntimeDropRefOp` from the Async dialect.

## Integration Points

This pass follows reference-count insertion, especially `AsyncRuntimeRefCounting.cpp`, to simplify redundant ownership increments and decrements. It should run before final lowering or code generation so unnecessary runtime ref-count calls are eliminated.

## Risks

The analysis is block-local for cancellation and intentionally conservative around function calls. Nested-region ancestor tracking is required so uses inside operations such as `scf.if` are ordered in the parent block; missing an ancestor would allow unsafe cancellation. Erasing pairs immediately during the walk could invalidate iterators, so delayed erasure is part of correctness.

## Test/build signals

Build signals include generated Async ref-counting optimization pass definitions and linking with Async and Func dialects. Test signals include removal of simple matching add/drop pairs, preservation across mismatched counts, preservation when a function call ownership transfer is followed by later non-call use, nested-region user ordering, and debug logs reporting cancellable operation counts.
