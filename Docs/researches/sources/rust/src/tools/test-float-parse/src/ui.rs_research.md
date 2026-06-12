# Research: sources/rust/src/tools/test-float-parse/src/ui.rs

## Purpose

This module wraps progress-bar display and final result reporting for the float parser test runner.

## Important APIs and Data Structures

Important APIs are `Progress`, `Progress::new`, `update`, `complete`, `println`, `finish_all`, `set_panic_hook`, and the `NoDebug<T>` wrapper. Progress style templates define live and final bar formatting.

## Control Flow

For each `TestInfo`, `Progress::new` creates an indicatif progress bar and stores a final-style closure. During execution, `update` moves the bar and failure count. `complete` colors and finalizes the bar based on success, timeout, or failure-limit exit. `finish_all` prints per-generator summaries and returns process success or failure.

## Dependencies

Dependencies are `indicatif`, standard IO, `ExitCode`, and crate-internal `Completed`, `Config`, `EarlyExit`, `FinishedAll`, and `TestInfo` types.

## Integration Points

It integrates with `lib.rs` through `Progress` stored on each `TestInfo` and through `ui::finish_all` at the end of a run. The panic hook integration works around hidden panic output when progress bars are active.

## Risks

Risks include progress state assumptions: `complete` unwraps an installed progress bar, and `finish_all` unwraps completed test state. Incorrect total positions or final totals can make output misleading even if validation logic is correct.

## Test and Build Signals

Signals are human-readable progress output, final summaries, correct exit codes, and panic messages remaining visible when a generator panics.
