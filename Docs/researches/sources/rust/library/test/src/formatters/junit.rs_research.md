# Research: sources/rust/library/test/src/formatters/junit.rs

## Purpose
Implements JUnit XML output for completed test runs.

## Important APIs/data structures
`JunitFormatter<T>` stores an output sink and a deferred `results` vector of `(TestDesc, TestResult, Duration, Vec<u8>)`. Helpers include `str_to_cdata` and class-name parsers for unit, doctest, integration, and unknown tests.

## Control flow
Run start writes the XML header. Individual results are buffered because testsuite aggregate attributes are known only at finish. `write_run_finish` emits `<testsuites>`, one `<testsuite>`, and `<testcase>` entries with failure, timeout, benchmark, or stdout nodes.

## Dependencies
Depends on `OutputFormatter`, console state, `TestResult`, `time`, `TestDesc`, and `TestType`.

## Integration points
Selected by `console::get_formatter` for unstable `--format=junit`. Discovery methods deliberately return unimplemented errors.

## Risks
XML attributes are manually formatted and not fully escaped, especially failure messages and names. Ignored tests are counted as skipped but no testcase is emitted.

## Test/build signals
Trait implementation compiles. XML well-formedness and parser compatibility are the key runtime signals.
