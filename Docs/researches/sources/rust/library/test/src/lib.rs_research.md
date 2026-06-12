# Research: sources/rust/library/test/src/lib.rs

## Purpose
Provides the main libtest crate: public harness APIs, CLI entry points, filtering, scheduling, process/thread execution, panic handling, output capture, and benchmark/test conversion.

## Important APIs/data structures
Public APIs include `test_main`, `test_main_with_exit_callback`, `test_main_static`, `test_main_static_abort`, `run_tests`, `filter_tests`, `convert_benchmarks_to_tests`, `run_test`, `assert_test_result`, and `ERROR_EXIT_CODE`. Internal structures include `FilteredTests`, `RunningTest`, and timeout queue entries.

## Control flow
`test_main_inner` parses options, installs capture-related panic/spawn hooks, and delegates to console listing or running. `run_tests` filters, converts benches as needed, emits events, schedules tests serially or concurrently, tracks timeouts, applies fail-fast, and runs real benchmarks serially at the end. `run_test` ignores tests when requested, runs tests in process or subprocess for panic-abort, and sends `CompletedTest`.

## Dependencies
Depends on all local modules: benchmark, CLI, console, events, formatters, helpers, options, stats, terminal, result, time, and types, plus `std` process, panic, thread, channel, and capture internals.

## Integration points
Entry point for rustc-generated test harnesses and rustdoc doctest timing. It bridges generated `TestDescAndFn` values to console formatters.

## Risks
Panic-abort subprocess coordination relies on environment variables and current executable path. Output capture hooks affect spawned threads. Timeout events warn but do not kill in-process tests.

## Test/build signals
Extensively covered by `src/tests.rs`; build requires unstable internal features declared at crate root.
