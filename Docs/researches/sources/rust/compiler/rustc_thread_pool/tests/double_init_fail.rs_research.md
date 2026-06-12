# Research: sources/rust/compiler/rustc_thread_pool/tests/double_init_fail.rs

## Purpose
This integration test verifies that the global thread pool can only be initialized once and that the second initialization reports the expected user-facing error.

## Important APIs/Data Structures
The test uses `rustc_thread_pool::ThreadPoolBuilder` and the standard `Error::source` API.

## Control Flow
The test calls `ThreadPoolBuilder::new().build_global()` once and expects success. It calls the same API again, unwraps the error, asserts there is no underlying source error, and checks the exact error string.

## Dependencies
The file depends on `std::error::Error` and `rustc_thread_pool::ThreadPoolBuilder`.

## Integration Points
This exercises global registry initialization and `ThreadPoolBuildError` formatting. It complements unit tests that build local pools by validating the singleton global-pool path.

## Risks
The assertion uses an exact error string, so intentional diagnostic wording changes require updating the test. Because global initialization is process-wide, this integration test must remain isolated from other tests that initialize the global pool in the same process.

## Test/Build Signals
The test is ignored on `emscripten` and `wasm` target families. Passing it signals that duplicate global initialization is rejected deterministically and without a nested source error.
