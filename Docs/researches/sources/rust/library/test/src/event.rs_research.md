# Research: sources/rust/library/test/src/event.rs

## Purpose
Defines the event protocol between the low-level test runner and console/formatter layer.

## Important APIs/data structures
`CompletedTest` carries `TestId`, `TestDesc`, `TestResult`, optional `TestExecTime`, and captured stdout. `TestEvent` variants are `TeFiltered`, `TeWait`, `TeResult`, `TeTimeout`, and `TeFilteredOut`.

## Control flow
`run_tests` constructs events as filtering completes, tests are queued, timeouts are noticed, and results arrive. `console::on_test_event` consumes them to update state and write output.

## Dependencies
Depends on `TestResult`, `TestExecTime`, `TestDesc`, and `TestId`.

## Integration points
This is the central boundary between execution (`lib.rs`) and presentation (`console.rs` plus `formatters`).

## Risks
Adding fields or variants requires coordinated updates to all formatters and state handling. Cloning events copies captured output buffers.

## Test/build signals
Compile failures identify missing variant handling. Runtime coverage comes from libtest self-tests that exercise runner output.
