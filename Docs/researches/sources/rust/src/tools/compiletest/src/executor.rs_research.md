# Research: sources/rust/src/tools/compiletest/src/executor.rs

## Purpose

`executor.rs` is compiletest's in-tree replacement for the subset of libtest needed to filter, schedule, run, capture, and report tests.

## Important APIs and Data Structures

- `run_tests()` is the suite executor entry point.
- `CollectedTest`, `CollectedTestDesc`, and `ShouldFail` are the test descriptors produced by collection.
- Internal scheduling types include `TestId`, `RunningTest`, `TestCompletion`, `TestOutcome`, `TestThreadArgs`, and `CaptureKind`.
- `filter_tests()` implements libtest-compatible name filtering and skip filtering.
- `get_concurrency()` reads `RUST_TEST_THREADS` or available parallelism.

## Control Flow

`run_tests()` filters collected tests, starts JSON suite reporting, and spawns up to the concurrency limit. Ignored tests are completed without a thread unless `--ignored` is active. Running tests report through an MPSC channel while `DeadlineQueue` emits timeout events. Each test thread captures output if configured, runs `runtest::run()` inside `catch_unwind()`, converts panics plus `ShouldFail` into `TestOutcome`, and sends completion to the listener.

## Dependencies

The module depends on `common::Config` and `TestPaths`, `output_capture`, `panic_hook`, local `deadline` and `json` modules, threading, channels, panic handling, environment variables, and `camino`.

## Integration Points

`lib.rs` hands collected tests to `executor::run_tests()`. Test execution re-enters the rest of compiletest through `crate::runtest::run()`. Bootstrap consumes JSON messages emitted by `executor/json.rs`.

## Risks

Fail-fast intentionally leaks the receiver to prevent in-flight send panics. Panics after a completion message still panic the scheduler when joining. Filtering retains libtest substring behavior except `--exact` uses `filterable_path`. Captured panic output relies on thread-local panic hook state.

## Test and Build Signals

Integration signals include correct JSON stream parsing by bootstrap, stable parallel execution, `RUST_TEST_THREADS` validation, timeout notifications after 60 seconds, ignored/up-to-date reporting, and correct `//@ should-fail` inversion behavior.
