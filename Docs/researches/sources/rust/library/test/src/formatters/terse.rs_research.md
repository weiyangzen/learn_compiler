# Research: sources/rust/library/test/src/formatters/terse.rs

## Purpose
Implements compact test output using one-character progress markers plus detailed failure sections.

## Important APIs/data structures
`TerseFormatter<T>` tracks output, color usage, multithreaded mode, max name length, completed count, current output column, and total test count. `QUIET_MODE_MAX_COLUMN` controls progress line wrapping.

## Control flow
Run start prints the count and shuffle seed. Passing tests print `.`, ignored tests print `i`, failures print the test name and `FAILED`, and benchmarks print a bench line. Finish prints optional successful output, failures, and the aggregate result line.

## Dependencies
Depends on `OutputFormatter`, benchmark formatting, console state, `TestResult`, `NamePadding`, `TestDesc`, terminal colors, and timeout constants.

## Integration points
Selected for `--format=terse` and `--quiet`.

## Risks
Progress count and column state must stay correct when failures interrupt a short-result line. Time-failure output is grouped with ordinary failures in result handling.

## Test/build signals
Compile-time trait checks plus libtest self-tests for output modes and ignored-test details.
