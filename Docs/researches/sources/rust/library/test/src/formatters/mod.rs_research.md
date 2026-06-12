# Research: sources/rust/library/test/src/formatters/mod.rs

## Purpose
Defines the shared output formatter trait and exports the concrete pretty, terse, JSON, and JUnit formatters.

## Important APIs/data structures
`OutputFormatter` specifies discovery, run-start, test-start, timeout, result, run-finish, and merged-doctest timing methods. `write_stderr_delimiter` appends a stable stderr section header to captured subprocess output.

## Control flow
Console code invokes trait methods in response to `TestEvent`s. Concrete modules implement the behavior for each output format.

## Dependencies
Depends on console state types, `TestResult`, `time`, `TestDesc`, and `TestName`.

## Integration points
This module is the formatting contract used by `console.rs` and by subprocess handling in `lib.rs` for stderr delimiters.

## Risks
Changing the trait requires updating all formatter implementations. The stderr delimiter writes with `unwrap`, relying on `Vec<u8>` writes never failing.

## Test/build signals
Compilation validates all formatter implementations. Output snapshot-style tests would be the strongest behavioral signal.
