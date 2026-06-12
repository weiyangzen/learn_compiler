# Research: sources/rust/compiler/rustc_thread_pool/src/registry.rs

## Purpose
Implements the thread-pool registry, worker-thread state, global registry initialization, work injection, work stealing, lifecycle termination, and worker wait/yield behavior.

## Important APIs/Data Structures
Key types are `ThreadBuilder`, sealed `ThreadSpawn`, `DefaultSpawn`, `CustomSpawn`, `Registry`, `RegistryId`, `ThreadInfo`, `WorkerThread`, and `XorShift64Star`. `Registry` owns worker info, sleep state, injected job queue, broadcast queues, handlers, and a termination counter. `WorkerThread` owns local deque, broadcast stealer, FIFO queue, index, RNG, and registry `Arc`.

## Control Flow
`Registry::new` computes thread count, creates worker and broadcast queues, builds the registry, spawns workers, and uses a terminator guard for partial failures. Global initialization uses `Once`; unsupported thread creation can fall back to a leaked single-thread worker. `in_worker` executes directly on matching workers, injects and blocks from outside, or cross-injects while the current worker keeps processing its own pool. Worker loops set current TLS, signal priming, run until termination, execute jobs, steal work, and signal stop.

## Dependencies
Depends on `crossbeam_deque`, `smallvec`, latch types, `Sleep`, `JobRef`, `StackJob`, `JobFifo`, TLV, unwind helpers, and public builder handler types from `lib.rs`.

## Integration Points
All public scheduling APIs route through the registry. `join`, `scope`, `broadcast`, `spawn`, and `ThreadPool` methods push or inject jobs here. `mark_blocked` and `mark_unblocked` integrate with deadlock detection in sleep state.

## Risks
Global mutable registry state is protected by `Once` but remains unsafe. Termination counts must balance for async jobs. Worker TLS raw pointers must only be used while the worker is alive. Work stealing, sleeping, and latch notification memory ordering must prevent lost work and deadlocks. Panic in worker infrastructure aborts to avoid corrupted state.

## Test/Build Signals
Signals include thread-pool integration tests, broadcast/scope/join unit tests, double global initialization, zero-thread initialization, scoped threadpool tests, panic tests, and any hang/deadlock under repeated scheduling.
