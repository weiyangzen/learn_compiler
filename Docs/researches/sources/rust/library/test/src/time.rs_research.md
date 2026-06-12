# Research: sources/rust/library/test/src/time.rs

## Purpose
Defines test execution timing, reporting thresholds, timeout warnings, and formatting of durations.

## Important APIs/data structures
`TEST_WARN_TIMEOUT_S` is the long-running warning threshold. `TestExecTime` and `TestSuiteExecTime` wrap `Duration`. `TimeThreshold` stores warn and critical durations. `TestTimeOptions` stores error-on-excess and per-test-type thresholds.

## Control flow
`get_default_test_timeout` returns now plus 60 seconds. `TimeThreshold::from_env_var` parses `WARN,CRITICAL` millisecond values and validates ordering. `TestTimeOptions::new_from_env` loads unit, integration, and doctest thresholds or defaults. `is_warn` and `is_critical` select thresholds by `TestType`.

## Dependencies
Depends on environment variables and `TestDesc`/`TestType`.

## Integration points
CLI creates `TestTimeOptions`; runner records `TestExecTime`; formatters display and color times; `test_result.rs` turns critical excess into `TrTimedFail` when requested.

## Risks
Invalid environment variables panic. Some targets do not support `Instant`, and console code avoids suite timing there.

## Test/build signals
`src/tests.rs` covers time reporting, threshold selection, and error-on-excess behavior.
