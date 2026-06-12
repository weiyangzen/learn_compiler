# Research: sources/rust/library/test/src/test_result.rs

## Purpose
Classifies raw test execution outcomes into libtest `TestResult` values.

## Important APIs/data structures
`TestResult` variants are `TrOk`, `TrFailed`, `TrFailedMsg`, `TrIgnored`, `TrBench`, and `TrTimedFail`. `TR_OK` is the special secondary-process success code.

## Control flow
`calc_result` compares panic payload presence and message text to `ShouldPanic`, then optionally converts success to timed failure when `ensure-time` thresholds are exceeded. `get_result_from_exit_code` maps subprocess exit status, Unix signals, Windows fast-fail, and platform-specific abort statuses, then applies the same time-failure check.

## Dependencies
Depends on panic payload `Any`, platform process status extensions, `BenchSamples`, `ShouldPanic`, time options, and `TestDesc`.

## Integration points
Called from in-process execution, spawned subprocess execution, and panic-abort secondary processes in `lib.rs`.

## Risks
Platform exit-code mappings are subtle. Expected-panic string matching only recognizes `String` and `&'static str` payloads.

## Test/build signals
`src/tests.rs` covers should-panic success/failure, panic message matching, non-string payloads, and time failures.
