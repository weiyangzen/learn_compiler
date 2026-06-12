# Research: sources/rust/compiler/rustc_thread_pool/src/worker_local.rs

## Purpose
This module implements `WorkerLocal<T>`, a per-worker storage container associated with the current thread pool. It lets code allocate one value per worker and access only the value for the currently running worker.

## Important APIs/Data Structures
`CacheAligned<T>` is a 64-byte aligned wrapper used to reduce false sharing between worker-local values.

`WorkerLocal<T>` stores `locals: Vec<CacheAligned<T>>` and the `Arc<Registry>` for the pool where it was created.

`WorkerLocal::new` builds one value per worker by calling an initializer with each worker index. `into_inner` returns all values. `WorkerLocal<Vec<T>>::join` flattens vector locals.

`Deref` is implemented so `*worker_local` accesses the current worker's value. `WorkerLocal<T>` is `Sync` when `T: Send`.

## Control Flow
Creation calls `Registry::current()` and sizes the locals vector to `registry.num_threads()`. On dereference, `current` reads `WorkerThread::current`, verifies the current worker exists and belongs to the same registry, then indexes by `worker_thread.index`.

If dereferenced outside the creating pool, it panics with a fixed message. Consuming APIs do not require worker context.

## Dependencies
This file depends on `std::{fmt, ops::Deref, sync::Arc}` and crate internals `registry::{Registry, WorkerThread}`.

## Integration Points
The type is tied to registry TLS set by worker execution. It is useful for algorithms running inside a pool that need per-worker buffers or counters without locking. Debug formatting exposes only the registry id, not the local values.

## Risks
The unsafe `Sync` impl relies on the dereference check ensuring only one worker can access a given slot through shared references. Incorrect worker identity or registry comparison would break that assumption. Access outside the originating pool is a runtime panic, so callers must structure creation and use carefully.

## Test/Build Signals
No listed file directly tests `WorkerLocal`, but `src/tests.rs::cleared_current_thread` protects the worker TLS cleanup that `WorkerLocal::current` relies on. Build signals require `Registry::current`, `WorkerThread::current`, and worker indices to remain consistent.
