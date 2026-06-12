# Research: sources/llvm-project/mlir/lib/ExecutionEngine/AsyncRuntime.cpp

## Purpose
This file implements a reference runtime for MLIR Async dialect lowering. It provides tokens, values, groups, reference counting, await/execute scheduling, error states, and dynamic-library symbol registration for the MLIR execution engine.

## Important APIs/data structures
- `AsyncRuntime` owns a process-global `llvm::DefaultThreadPool` and a debug count of live ref-counted objects.
- `State` represents unavailable, available, or error terminal states.
- `RefCounted` is the base class for async runtime objects with atomic reference counts.
- `AsyncToken`, `AsyncValue`, and `AsyncGroup` model async completion, payload storage, and grouped completion respectively.
- Exported C APIs include create/addref/dropref/emplace/error/await routines, coroutine resume scheduling routines, group routines, `mlirAsyncRuntimGetNumWorkerThreads`, and `mlirAsyncRuntimePrintCurrentThreadId`.
- `__mlir_execution_engine_init` registers symbols in a `StringMap<void *>`; `__mlir_execution_engine_destroy` resets the runtime.

## Control Flow
Runtime objects are allocated with references that account for both user ownership and eventual producer completion. Emplacing or setting error transitions token/value state under a mutex, notifies waiters, runs queued awaiters, and drops the producer reference. Await calls block on condition variables until terminal state. `mlirAsyncRuntimeExecute` schedules coroutine resume on the thread pool. Await-and-execute functions either run the resume immediately if ready or enqueue it as an awaiter. Groups track pending token count, rank assignment, and number of errors; adding a token either decrements immediately if the token is ready or registers an awaiter while holding a temporary group reference.

## Dependencies
The file depends on `mlir/ExecutionEngine/AsyncRuntime.h`, LLVM `StringMap`, LLVM `ThreadPool`, and C++ atomics, mutexes, condition variables, functions, vectors, and threads.

## Integration Points
The async lowering runtime ABI resolves through exported C symbols. The execution engine can load this shared library and call `__mlir_execution_engine_init` to register addresses without relying only on dynamic symbol visibility. The destroy hook is invoked by `ExecutionEngine` teardown for libraries that provide init/destroy callbacks.

## Risks
Reference counting is manual and assert-heavy; incorrect lowering or API misuse can leak or delete objects while callbacks hold locks. Group size is fixed at construction and adding too many tokens asserts. Awaiters execute inline during state transitions or group completion, so callbacks must not create deadlocks. The worker-thread count symbol contains a spelling typo, `mlirAsyncRuntimGetNumWorkerThreads`, which is part of the exported ABI here.

## Test/build signals
Build coverage is the `mlir_async_runtime` shared library, with hidden visibility and Linux link options to avoid exporting dependency symbols. Tests should cover token/value completion, error propagation, group await semantics, await-and-execute scheduling, reference drops before producer completion, dynamic-library init/destroy registration, and thread pool execution.
