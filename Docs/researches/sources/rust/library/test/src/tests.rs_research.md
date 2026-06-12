# Research: sources/rust/library/test/src/tests.rs

## Purpose
Provides libtest self-tests for filtering, ignored tests, should-panic handling, timing, shuffling, metrics, benchmarking, and output behavior.

## Important APIs/data structures
Builds `TestOpts`, sample `TestDescAndFn` values, `TestDesc`, `TestResult`, `TestExecTime`, and uses helpers from `helpers::shuffle` and `helpers::metrics`.

## Control flow
Tests construct synthetic test lists and invoke `run_tests`, `run_test`, `filter_tests`, option parsing, and benchmark helpers. Assertions inspect completed events, results, ordering, captured output, and failure summaries.

## Dependencies
Depends on the parent crate internals, mpsc channels, sync primitives, time types, and local modules.

## Integration points
This file is the broad regression suite for `lib.rs`, `cli.rs`, `test_result.rs`, `time.rs`, `helpers`, and formatter-adjacent behavior.

## Risks
Many tests depend on synthetic fixtures matching rustc-generated descriptors. Concurrency-sensitive paths may need careful synchronization to avoid flaky tests.

## Test/build signals
These are direct `cargo test` signals for the `test` crate when internal tests are enabled.
