# Research: sources/llvm-project/mlir/lib/Dialect/Async/Transforms/AsyncToAsyncRuntime.cpp

## Purpose
Implements lowering from high-level MLIR async operations to `async.runtime` and `async.coro` operations. It handles two related paths: outlining `async.execute` regions into private coroutine-backed `func.func` functions, and converting `async.func`/`async.call`/`async.return` to ordinary func dialect operations with coroutine runtime behavior.

## Important APIs/data structures
Key pass classes are `AsyncToAsyncRuntimePass` and `AsyncFuncToAsyncRuntimePass`. `CoroMachinery` records the lowered coroutine function, optional completion token, async result values, coroutine handle, entry, lazy error block, cleanup blocks, and suspend block. Main helpers include `setupCoroMachinery`, `setupSetErrorBlock`, `outlineExecuteOp`, and `populateAsyncFuncToAsyncRuntimeConversionPatterns`. Rewrite patterns cover `CreateGroupOp`, `AddToGroupOp`, `async::FuncOp`, `async::CallOp`, `async::ReturnOp`, `AwaitOp`, `AwaitAllOp`, `async::YieldOp`, and `cf::AssertOp`.

## Control Flow
`setupCoroMachinery` splits the original entry block, creates runtime token/value storage, starts coroutine state, appends cleanup and suspend blocks, sets `llvm.passthrough = presplitcoroutine`, and returns the runtime objects. `outlineExecuteOp` clones captured constants, collects dependencies/body operands/captures, builds a private function, awaits dependencies and operands, clones the body, adds coroutine machinery, inserts the initial suspend/resume handoff, then replaces `async.execute` with a call. Await lowering either emits blocking `async.runtime.await` plus error assert outside coroutines, or splits blocks inside coroutines into suspend/resume/error-check/continuation paths. Returns and yields store payloads, mark values/tokens available, and branch to cleanup.

## Dependencies
Uses Async, Func, CF, SCF, Arith dialects, SCF-to-CF conversion patterns, dialect conversion, region utilities, symbol tables, and the local `cloneConstantsIntoTheRegion` helper from `PassDetail.h`.

## Integration Points
Exports async-runtime conversion population for use by other passes. The passes depend on generated pass definitions from `mlir/Dialect/Async/Passes.h.inc` and are built into `MLIRAsyncTransforms`.

## Risks
CFG surgery is dominance-sensitive, especially duplicate cleanup for destroy paths. Await lowering depends on correct coroutine membership tracking. Blocking await lowering is intentionally delayed for awaits nested in `async.execute` during async-func conversion. Runtime error propagation relies on lazy set-error block insertion.

## Test/build signals
Build coverage comes through `MLIRAsyncTransforms` and `MLIRAsyncPassIncGen`. Useful tests are MLIR pass tests that check `async-to-async-runtime`, `async-func-to-async-runtime`, await error paths, outlined execute functions, SCF nested in async regions, and coroutine cleanup dominance.
