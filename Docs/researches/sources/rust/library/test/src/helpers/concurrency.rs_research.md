# Research: sources/rust/library/test/src/helpers/concurrency.rs

## Purpose
Determines the default number of concurrent test threads.

## Important APIs/data structures
`get_concurrency` returns a `usize`, either from `RUST_TEST_THREADS` parsed as `NonZero<usize>` or from `thread::available_parallelism()`.

## Control flow
The environment variable wins. Invalid or zero values panic. Without the variable, available parallelism is queried and falls back to 1.

## Dependencies
Depends on `std::env`, `std::num::NonZero`, and `std::thread`.

## Integration points
Used by `console::get_formatter` to decide multithreaded formatting and by `lib.rs::run_tests` when `--test-threads` is absent.

## Risks
Environment misconfiguration causes a panic rather than a parse error. Available parallelism can vary across CI hosts.

## Test/build signals
Runtime signal is the number of simultaneous tests. Unit tests should isolate environment variables if added.
