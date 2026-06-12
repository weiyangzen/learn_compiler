# Research: sources/rust/src/tools/test-float-parse/src/main.rs

## Purpose

This binary entry point parses command-line arguments for the float parsing tool, lists registered tests, and invokes the library runner with the selected configuration.

## Important APIs and Data Structures

Important structures are the `HELP` string, `ArgMode` state machine, `main`, and `parse_args`. Parsed outputs are `tfp::Config`, include filters, and exclude filters.

## Control Flow

`main` warns on debug builds, handles `--help` and `--list`, then calls `parse_args`. The parser walks arguments in a small mode machine for options that require values, handles `--skip-huge` and `--all`, accumulates include/exclude filters, and delegates to `tfp::run`.

## Dependencies

Dependencies are `std::env::args`, `ExitCode`, `Duration`, and the library crate imported as `test_float_parse`. It depends on the library's `Config`, `register_tests`, and `run` APIs.

## Integration Points

It integrates shell usage with the library test engine. `--list` exposes the registered test names used for filtering, and `--all` supports Rust build-system flows that need to reset earlier filtering.

## Risks

Risks include panic-based argument errors, no final check for a dangling option mode, and `--max-failures none` setting a disable flag that the runner must honor correctly. Debug-mode sleep can surprise quick smoke tests.

## Test and Build Signals

Signals are CLI smoke tests such as `--help`, `--list`, selected include/exclude filters, and invalid-option behavior. Full correctness depends on the library runner and validator.
