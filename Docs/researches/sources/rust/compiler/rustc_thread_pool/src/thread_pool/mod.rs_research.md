# Research: sources/rust/compiler/rustc_thread_pool/src/thread_pool/mod.rs

## Purpose
This module defines the user-facing `ThreadPool` type and associated global helper APIs for worker identity and cooperative yielding. It wraps a `Registry` and exposes explicit pool execution, scoped work, asynchronous spawning, broadcasting, and lifecycle behavior.

## Important APIs/Data Structures
`ThreadPool` contains an `Arc<Registry>`. Construction is via `ThreadPool::build` from a `ThreadPoolBuilder`; deprecated `ThreadPool::new` converts from `Configuration`.

Public methods include `install`, `broadcast`, `current_num_threads`, `current_thread_index`, `current_thread_has_pending_tasks`, `join`, `scope`, `scope_fifo`, `in_place_scope`, `in_place_scope_fifo`, `spawn`, `spawn_fifo`, `spawn_broadcast`, `yield_now`, and `yield_local`.

Free functions `current_thread_index`, `current_thread_has_pending_tasks`, `yield_now`, and `yield_local` operate on the current worker thread, if any. `Yield` reports `Executed` or `Idle`.

## Control Flow
`install` delegates to `registry.in_worker`, making nested `join`, `scope`, and spawn operations use this pool. `join`, `scope`, and `scope_fifo` are convenience wrappers that call the corresponding crate-level operation inside `install`.

`in_place_scope` and `in_place_scope_fifo` create scopes that spawn into this pool without requiring the calling thread itself to become a worker in the same way as `install`.

`spawn` and `spawn_fifo` call the unsafe spawn internals with this pool's registry, asserting by API design that the registry is live. `broadcast` and `spawn_broadcast` similarly call broadcast internals.

Dropping `ThreadPool` calls `registry.terminate`; worker threads finish queued work and then stop. `wait_until_stopped` drops the pool and waits on the cloned registry.

## Dependencies
The module depends on `registry::{Registry, ThreadSpawn, WorkerThread}`, `broadcast`, scope internals, and crate APIs for `join`, `scope`, `scope_fifo`, and spawn. It also uses standard `Arc`, `fmt`, and error traits.

## Integration Points
This is the main public facade over the registry. It connects `ThreadPoolBuilder` to runtime execution, exposes registry worker metadata, routes asynchronous work to `spawn/mod.rs`, and routes broadcast work to the broadcast module.

The free current-thread and yield helpers depend on `WorkerThread::current`, the same TLS state tested by `src/tests.rs`.

## Risks
`install` can yield while waiting for work in another pool, so user assumptions about sequential execution on one-thread pools can be wrong. Methods that delegate to unsafe internals rely on the `ThreadPool` owning a non-terminated registry. Pending-task checks are inherently racy because other workers may steal local deque entries.

## Test/Build Signals
`thread_pool/tests.rs` covers panic propagation, worker shutdown, sleepers stopping, stack/thread-name build failures, self-install, spawn order, in-place scopes, and yield behavior. `src/tests.rs` covers current-thread APIs and builder callbacks.
