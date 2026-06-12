# Research: sources/llvm-project/mlir/lib/Dialect/Async/Transforms/AsyncRuntimeRefCounting.cpp

## Purpose

`AsyncRuntimeRefCounting.cpp` inserts reference-counting operations for Async runtime tokens, groups, and values. It provides both an automatic liveness-based pass and a policy-based pass for known runtime operation ownership conventions.

## Important APIs/data structures

- `AsyncRuntimeRefCountingPass` implements automatic reference counting.
- `AsyncRuntimePolicyBasedRefCountingPass` implements policy-driven reference counting.
- `dropRefIfNoUses` inserts an immediate `async.runtime.drop_ref` for unused ref-counted values.
- `walkReferenceCountedValues` validates that high-level async ops are already lowered and then visits ref-counted block arguments and operation results.
- Automatic helpers include `addDropRefAfterLastUse`, `addAddRefBeforeFunctionCall`, `addDropRefInDivergentLivenessSuccessor`, and `addAutomaticRefCounting`.
- The policy vector stores callbacks from `OpOperand` to signed reference count deltas.

## Control Flow

The shared walker first rejects remaining high-level `async.execute`, `async.await`, `async.await_all`, and `async.yield` because reference counting must run after runtime lowering. It then processes ref-counted block arguments and op results.

The automatic pass treats each ref-counted value as created with a `+1` reference. It drops unused values immediately, uses `Liveness` to insert `drop_ref` after last non-return-like uses in blocks where the value dies, inserts `add_ref` before function calls that pass the value to callees, and handles divergent successor liveness by inserting `drop_ref` in successor blocks or new reference-counting blocks. It skips `async.coro.suspend` terminators for the documented coroutine resume/cleanup flow.

The policy pass applies configured rules to each use. The default policy drops tokens/groups after runtime error checks, drops async values after runtime load, and drops tokens after adding them to a group.

## Dependencies

The file depends on MLIR `Liveness`, Async pass definitions and IR, ControlFlow branch ops, Func call ops, and LLVM small sets/maps. It creates Async runtime operations such as `RuntimeDropRefOp`, `RuntimeAddRefOp`, `RuntimeIsErrorOp`, `RuntimeLoadOp`, and `RuntimeAddToGroupOp`.

## Integration Points

This pass is part of the Async-to-runtime lowering pipeline after high-level async operations are converted to runtime/coroutine operations. The optimizer in `AsyncRuntimeRefCountingOpt.cpp` can remove redundant add/drop pairs introduced here.

## Risks

The automatic pass relies on liveness within the defining region and may extend lifetimes for nested-region uses. It fails on non-return-like terminators selected as last users and on divergent successors with block arguments. Function calls are treated as ownership transfer points requiring `add_ref`. Running before high-level async lowering is explicitly rejected because later lowering would invalidate ownership placement.

## Test/build signals

Build signals include generated Async pass definitions and linking with Liveness, Async IR, ControlFlow, and Func. Test signals include insertion after last uses, function-call `add_ref`, divergent successor reference-counting blocks, immediate drops for unused values, policy-based drops for runtime load/error/add-to-group, and diagnostics when high-level async ops or unsupported terminators remain.
