# Research: sources/rust/compiler/rustc_thread_pool/src/job.rs

## Purpose
Defines the internal erased job representation used by the thread pool, including stack-owned jobs for `join`/blocking operations, heap jobs for scopes/spawns, reference-counted broadcast jobs, job results, and FIFO indirection.

## Important APIs/Data Structures
`Job` is an unsafe internal trait with `execute(*const ())`. `JobRef` erases concrete job type and stores a data pointer plus execute function; each ref must execute exactly once unless explicitly designed otherwise. `StackJob` stores a closure, result, latch, and TLV. `HeapJob` owns a boxed `FnOnce(JobRefId)`. `ArcJob` supports multiple `JobRef`s for broadcast-like repeated execution. `JobFifo` wraps a `crossbeam_deque::Injector` for FIFO priority.

## Control Flow
Callers create a job, convert it to `JobRef`, and push/inject it into a registry. Worker execution calls `JobRef::execute`, which dispatches to the concrete `Job::execute`. Stack jobs catch panics into `JobResult`, set TLV, and set their latch. Heap jobs reconstruct the box and run once. Arc jobs reconstruct an `Arc` clone and call a shared closure. FIFO jobs steal and execute the oldest queued job.

## Dependencies
Depends on `crossbeam_deque::Injector`, `Latch`, crate TLV support, and unwind helpers. Uses `UnsafeCell`, raw pointers, `Box::into_raw/from_raw`, and `Arc::into_raw/from_raw`.

## Integration Points
Used by `join`, `scope`, `broadcast`, `spawn`, and `registry` queues. Job IDs are used by scope and join wait paths to identify a specific pending job.

## Risks
Unsafe lifetime erasure is the main risk. A stack job must not outlive its stack frame, a heap job must execute exactly once to avoid leaks or double frees, and Arc job raw pointer balancing must be correct. Latches can invalidate memory after being set, so execution order around `Latch::set` matters.

## Test/Build Signals
Indirectly covered by join, scope, broadcast, spawn, panic, and compile-fail tests. Panic propagation tests exercise `JobResult`; FIFO ordering tests in scope tests exercise `JobFifo`, though several order tests are ignored.
