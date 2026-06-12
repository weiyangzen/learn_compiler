# Research: sources/rust/src/tools/linkchecker/tests/checks.rs

## Purpose

Integration tests for the `linkchecker` binary using fixture directories under the crate's `tests` directory.

## Important APIs/Data Structures

`run` invokes `CARGO_BIN_EXE_linkchecker` with a fixture dir. `broken_test` asserts failure and expected stdout text. `contains` normalizes Windows separators and supports `[..]` wildcards. `valid_test` asserts success.

## Control Flow

Each test runs the compiled binary on a fixture scenario, then checks status and output for expected diagnostics.

## Dependencies

Depends on Cargo integration-test environment variables, process spawning, and test fixtures in the linkchecker crate.

## Integration Points

Protects CLI behavior and diagnostic text for common linkchecking failures.

## Risks

Expected output matching is custom and line-based; diagnostic text changes require test updates. The tests do not cover every exception table entry or extra target dirs.

## Test/Build Signals

`cargo test -p linkchecker` should build the binary and run these. Failures indicate behavior or output regressions.
