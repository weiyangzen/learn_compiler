# Research: sources/rust/library/test/src/formatters/pretty.rs

## Purpose
Implements verbose human-readable test output with optional colors, aligned names, timing annotations, and failure/success sections.

## Important APIs/data structures
`PrettyFormatter<T>` stores output location, color flag, time options, max name length, and multithreaded mode. Helper methods write colored result words, plain text, execution times, and sorted result sections.

## Control flow
Run start prints the running count and optional shuffle seed. Test names print at start for serial runs and at result time for multithreaded runs. Finish optionally prints successes, always prints failures on failure, then emits the aggregate test result line.

## Dependencies
Depends on `OutputFormatter`, benchmark formatting, console state, `TestResult`, `TestDesc`, terminal colors, and time thresholds.

## Integration points
Selected for default pretty output and for list mode when JUnit discovery is requested.

## Risks
Concurrent output alignment depends on event order and padded name lengths. Timing colors require `exec_time` and `TestTimeOptions` to be present.

## Test/build signals
Self-tests in `src/tests.rs` cover sorted failure printing and timing behavior.
