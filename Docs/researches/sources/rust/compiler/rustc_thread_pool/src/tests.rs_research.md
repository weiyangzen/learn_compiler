# Research: sources/rust/compiler/rustc_thread_pool/src/tests.rs

## Purpose
This crate-level test module checks thread-pool configuration, worker identity APIs, lifecycle callbacks, panic handling in callbacks, deprecated configuration compatibility, default construction, and cleanup of current-worker thread-local state for custom spawn handlers.

## Important APIs/Data Structures
The tests use `ThreadPoolBuilder`, `ThreadPoolBuildError`, deprecated `Configuration`, `current_thread_index`, and `ThreadPool` methods such as `current_num_threads`, `current_thread_index`, and `install`.

`Arc<AtomicUsize>` counts handler calls, and `Barrier` synchronizes test threads with pool workers.

## Control Flow
`worker_thread_index` verifies that calls outside the pool return `None`, while `install` runs on a worker with an index below the configured size.

`start_callback_called` and `exit_callback_called` set handlers that increment counters and wait on barriers so the test can assert every worker invokes the handler.

`handler_panics_handled_correctly` installs start and exit handlers that panic, plus a panic handler that counts both phases. Barriers separate start-time and exit-time panic handling.

`configuration` calls the deprecated builder-style `Configuration` API to ensure compatibility. `cleared_current_thread` uses a custom `spawn_handler`, runs each worker, and asserts `current_thread_index()` is cleared after `thread.run()` returns.

## Dependencies
The file depends on standard atomics, `Arc`, and `Barrier`. It uses crate-level builder and error types and directly checks the crate `current_thread_index` helper.

## Integration Points
These tests cover `ThreadPoolBuilder` integration with registry thread creation, start/exit/panic handlers, deprecated configuration conversion, and the worker thread-local registration used by public current-thread APIs.

## Risks
Handler tests rely on all worker threads being scheduled and reaching barriers; a worker-start regression can hang rather than fail quickly. `cleared_current_thread` is important for custom thread providers such as WebAssembly-style worker pools because stale worker TLS could corrupt later pool usage.

## Test/Build Signals
Most tests are ignored on `emscripten` and `wasm` target families. `check_error_send_sync` is a compile-time trait signal that `ThreadPoolBuildError` remains `Send + Sync`.
