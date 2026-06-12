# Research: sources/rust/src/tools/compiletest/src/executor/json.rs

## Purpose

`executor/json.rs` emits libtest-compatible JSON suite and test events and tracks aggregate pass/fail/ignored counts.

## Important APIs and Data Structures

- `Listener` stores suite start time and counters for passed, failed, ignored, and filtered-out tests.
- Event methods are `suite_started()`, `test_started()`, `test_timed_out()`, `test_finished()`, and `suite_finished()`.

## Control Flow

The executor creates a listener, announces suite start, emits test start/timeout/finish messages as scheduling progresses, and finally emits a suite result. `test_finished()` maps `TestOutcome` to `ok`, `failed`, or `ignored`, includes optional failure or ignore messages, and forwards captured stdout if available.

## Dependencies

The module depends on `serde_json::json`, `Instant`, and executor-private `CollectedTest`, `TestCompletion`, and `TestOutcome`.

## Integration Points

Bootstrap parses this JSON stream and converts it to user-facing terminal output. `executor.rs` is the direct caller.

## Risks

The format intentionally resembles libtest, including `measured: 0`, but emits optional fields as `null`; bootstrap must continue accepting that. Printing is direct to stdout, so non-JSON stdout from elsewhere can interfere with consumers.

## Test and Build Signals

Signals include bootstrap successfully parsing suite/test events, correct final pass/fail boolean from `suite_finished()`, and sensible timeout/ignored messages in long or skipped tests.
