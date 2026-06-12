# Research: sources/rust/compiler/rustc_thread_pool/tests/init_zero_threads.rs

## Purpose
This integration test verifies that requesting zero threads for the global pool is accepted by the builder.

## Important APIs/Data Structures
The test uses `rustc_thread_pool::ThreadPoolBuilder`, specifically `num_threads(0)` and `build_global`.

## Control Flow
The test constructs a builder, sets `num_threads(0)`, initializes the global pool, and unwraps the result.

## Dependencies
The file depends only on `rustc_thread_pool::ThreadPoolBuilder`.

## Integration Points
This validates the builder/global-registry interpretation of zero threads, which generally means using the crate's default thread-count policy rather than literally creating an unusable zero-worker pool.

## Risks
Like other global-pool tests, it mutates process-global state. It must not run in the same test process after another global initialization. A change in zero-thread semantics would affect both builder validation and global initialization behavior.

## Test/Build Signals
The test is ignored on `emscripten` and `wasm` target families. Passing it signals that zero-thread global initialization remains accepted.
