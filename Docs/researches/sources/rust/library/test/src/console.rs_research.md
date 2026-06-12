# Research: sources/rust/library/test/src/console.rs

## Purpose
Provides the console-facing test runner, discovery listing, formatter selection, logging, and aggregate test state management.

## Important APIs/data structures
Key types are `OutputLocation<T>`, `ConsoleTestDiscoveryState`, and `ConsoleTestState`. Public API is `run_tests_console`; crate-visible helpers include `list_tests_console` and `get_formatter`.

## Control flow
Listing filters tests and emits discovery events through the selected formatter. Running computes max padded name length, builds a formatter, initializes state, starts a suite timer where supported, invokes `run_tests` with `on_test_event`, updates state from `CompletedTest`, and writes the final summary.

## Dependencies
Depends on `bench`, `cli`, `event`, formatter modules, concurrency helper, metrics, options, results, time, types, `filter_tests`, `run_tests`, and terminal abstraction.

## Integration points
Called by `lib.rs::test_main_inner`; formatters depend on its state structures and output wrapper.

## Risks
State counters must match event ordering. Fail-fast relaxes the assertion that all tests reached a terminal count. Logfile creation can fail before a run starts.

## Test/build signals
Behavior is indirectly covered by `src/tests.rs`, especially failure sorting and output/reporting paths.
