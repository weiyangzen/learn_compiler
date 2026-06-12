# Research: sources/rust/compiler/rustc_thread_pool/src/lib.rs

## Purpose
Defines the public crate surface for the rustc Rayon-core fork: thread pool construction, global pool initialization, join/scope/spawn/broadcast re-exports, error handling, and builder configuration.

## Important APIs/Data Structures
Public APIs include `ThreadPoolBuilder`, deprecated `Configuration`, `ThreadPoolBuildError`, `max_num_threads`, `current_num_threads`, `initialize`, and `FnContext`. It re-exports `join`, `join_context`, `scope`, `scope_fifo`, `in_place_scope`, `spawn`, `broadcast`, `Registry`, `ThreadBuilder`, and thread-pool yield/current-thread helpers. Handler type aliases cover panic, deadlock, start, exit, acquire, and release callbacks.

## Control Flow
Builder methods accumulate configuration, then `build` creates a `ThreadPool` and `build_global` initializes the global registry and waits for priming. `build_scoped` wraps a custom scoped spawn handler around `std::thread::scope`, runs a user callback with the pool, waits for stop, and resumes panics. Deprecated `Configuration` forwards to `ThreadPoolBuilder`. Error display/source methods expose initialization failures.

## Dependencies
Depends on internal modules `broadcast`, `job`, `join`, `latch`, `registry`, `scope`, `sleep`, `spawn`, `thread_pool`, `unwind`, `worker_local`, and `tlv`, plus standard `thread`, `env`, `io`, and error traits.

## Integration Points
This is the main API boundary consumed by rustc and tests. `ThreadPoolBuilder` feeds `Registry::new`; re-exports connect public calls to internal work-stealing modules. Environment variables `RAYON_NUM_THREADS` and deprecated `RAYON_RS_NUM_CPUS` influence default sizing.

## Risks
Builder defaults and environment parsing affect all implicit thread-pool use. Global pool initialization is one-time and cannot be reconfigured. Panic handlers that panic abort. Scoped pools can hang if leaked because scoped worker threads wait for pool termination.

## Test/Build Signals
The crate's listed integration tests cover global double init, zero-thread init, scoped threadpools, panics, stack overflow behavior, and scope join. Unit tests in join, scope, and broadcast exercise the re-exported APIs.
