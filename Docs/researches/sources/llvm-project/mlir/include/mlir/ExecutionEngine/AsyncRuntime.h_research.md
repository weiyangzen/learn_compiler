# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/AsyncRuntime.h

## Purpose

`AsyncRuntime.h` declares the C ABI for MLIR's reference async runtime used by Async dialect to LLVM lowering.

## Important APIs and Data Structures

Opaque runtime types include `AsyncToken`, `AsyncGroup`, and `AsyncValue`. ABI aliases include `ValueStorage`, `CoroHandle`, `CoroResume`, and `RefCountedObjPtr`. Exported functions create tokens/values/groups, manage reference counts, add tokens to groups, emplace ready states, set/query error states, await tokens/values/groups, retrieve async value storage, schedule coroutine tasks, schedule tasks after awaits, query worker-thread count, and print the current thread id.

## Control Flow

Lowered async IR creates runtime objects in not-ready states, schedules coroutine handles, and resumes tasks when tokens, values, or groups become ready. Await APIs block the caller, while await-and-execute APIs register continuations with the runtime's worker threads.

## Dependencies

The header depends only on C/C++ size and integer types plus platform-specific export attributes. Implementations provide the actual synchronization, reference counting, storage allocation, and threadpool behavior.

## Integration Points

Async dialect lowering emits calls to these symbols. Execution-engine users must link the async runtime library so JITed or compiled code can resolve the exported C functions.

## Risks

The ABI is pointer-opaque, so lifetime correctness relies on balanced `AddRef`/`DropRef` calls. Error-state propagation through groups must remain consistent. The exported function name `mlirAsyncRuntimGetNumWorkerThreads` appears without the "e" in "Runtime", so users must match the declared symbol exactly.

## Test/Build Signals

Signals include successful linking of async-lowered programs, tests for token/value/group readiness and error paths, coroutine continuation execution, reference-count lifetime tests, and dynamic symbol resolution in JIT runs.
