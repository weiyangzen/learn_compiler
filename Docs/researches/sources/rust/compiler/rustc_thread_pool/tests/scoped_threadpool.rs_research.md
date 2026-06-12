# Research: sources/rust/compiler/rustc_thread_pool/tests/scoped_threadpool.rs

## Purpose
This integration test verifies interactions between scoped thread-local values and thread-pool construction, including custom scoped spawn handlers and `ThreadPoolBuilder::build_scoped`.

## Important APIs/Data Structures
The file defines `Local(i32)` and a `scoped_tls::scoped_thread_local!` named `LOCAL`.

It uses `crossbeam_utils::thread::scope`, `ThreadPoolBuilder::spawn_handler`, `ThreadPoolBuilder::build_scoped`, and `ThreadPool::install`.

## Control Flow
`missing_scoped_tls` sets `LOCAL` in the caller, builds a normal pool, and verifies pool workers do not inherit the scoped TLS.

`spawn_scoped_tls_threadpool` borrows the current scoped local value, creates pool threads inside a `crossbeam` scope, sets `LOCAL` around each worker's `thread.run`, and verifies installed work sees the original value even if the caller temporarily changes `LOCAL`.

`build_scoped_tls_threadpool` performs the same validation through `build_scoped`, which internally handles scoped worker lifetime.

## Dependencies
The test depends on `crossbeam_utils`, `scoped_tls`, and `rustc_thread_pool::ThreadPoolBuilder`.

## Integration Points
This covers custom spawn handlers, scoped pool construction, worker `run`, and `install`. It is important for callers that need worker threads to borrow non-`'static` context safely during a scoped pool lifetime.

## Risks
Scoped TLS inheritance is explicit, not automatic. A normal pool must not accidentally inherit caller TLS, while scoped builders must keep borrowed values valid until worker shutdown. Incorrect lifetime handling in custom spawn or `build_scoped` would be unsound.

## Test/Build Signals
All tests are ignored on `emscripten` and `wasm` target families. Passing them signals scoped worker construction preserves borrowed TLS only when explicitly configured.
