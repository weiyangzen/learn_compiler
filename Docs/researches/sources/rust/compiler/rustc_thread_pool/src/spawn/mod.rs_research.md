# Research: sources/rust/compiler/rustc_thread_pool/src/spawn/mod.rs

## Purpose
This module implements global/static asynchronous task spawning for the thread pool. It exposes `spawn` for ordinary LIFO-biased scheduling and `spawn_fifo` for FIFO-biased local scheduling, both requiring `'static` closures because spawned jobs may outlive the caller's stack frame.

## Important APIs/Data Structures
`spawn<F>` and `spawn_fifo<F>` are public APIs accepting `FnOnce() + Send + 'static`.

`spawn_in` and `spawn_fifo_in` are unsafe internal variants that target a specific `Arc<Registry>` and require the registry not to have terminated.

`spawn_job` packages a closure as a `HeapJob` and returns a static `JobRef`. It increments the registry termination count before enqueueing and decrements it by calling `registry.terminate()` after the job body finishes.

`unwind::AbortIfPanic` protects the enqueue path: if constructing or injecting the job unexpectedly panics, the process aborts rather than leaking termination accounting.

## Control Flow
`spawn` looks up `Registry::current()` and calls `spawn_in`. `spawn_in` creates an abort guard, builds a job with `spawn_job`, injects or pushes it through `registry.inject_or_push`, then forgets the guard after successful enqueue.

`spawn_job` clones the registry into the heap job closure. When executed, the job runs `registry.catch_unwind(func)` so user panics are routed to the registry panic handler, then calls `registry.terminate()` to release the extra terminate count.

`spawn_fifo` mirrors `spawn` but calls `spawn_fifo_in`. FIFO enqueueing uses the current worker's private FIFO queue when called from inside the target pool; otherwise it injects into the registry's global queue.

## Dependencies
This file depends on crate job types (`HeapJob`, `JobRef`), `registry::Registry`, `tlv::Tlv`, and `unwind`. It uses `Arc` for registry lifetime management and `mem::forget` for the abort guard.

## Integration Points
`ThreadPool::spawn` and `ThreadPool::spawn_fifo` delegate directly to the unsafe registry-targeted functions here. Nested spawned jobs inherit the current registry through `Registry::current()`, which is why panic handlers and termination accounting remain associated with the originating pool.

The `Tlv::null()` value passed to `HeapJob::new` means ordinary static spawns do not capture a preserved thread-local value through this path.

## Risks
The internal functions are unsafe because enqueueing into a terminated registry would leave jobs with invalid lifecycle assumptions. Termination accounting must remain balanced: every `increment_terminate_count` must eventually be matched by job execution and `registry.terminate`. The abort guard is intentionally severe because panics in the scheduling path can otherwise leak jobs or keep a registry alive indefinitely.

## Test/Build Signals
`spawn/tests.rs` validates worker and non-worker spawn, panic forwarding, nested spawn panic handling, and pool lifetime while asynchronous tasks remain active. `thread_pool/tests.rs` also checks LIFO/FIFO ordering through `ThreadPool` wrappers.
