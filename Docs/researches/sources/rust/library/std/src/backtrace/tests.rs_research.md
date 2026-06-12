# Research: sources/rust/library/std/src/backtrace/tests.rs

## Purpose
This file unit-tests `std::backtrace` debug formatting, frame access, and unwind-safety marker behavior using fake frames.

## Important APIs/Data Structures
`generate_fake_frames` creates three `BacktraceFrame` values with `RawFrame::Fake` and predefined `BacktraceSymbol` metadata. Tests construct `Backtrace { inner: Inner::Captured(...) }` directly.

## Control Flow
`test_debug` formats a backtrace with `actual_start: 1` and compares pretty debug output, then formats again to verify lazy state remains stable. `test_frames` calls `frames()` and compares each frame's debug output. `backtrace_unwind_safe` checks `Backtrace: UnwindSafe + RefUnwindSafe`.

## Dependencies
The tests depend on private items from `super::*`, `crate::panic::RefUnwindSafe`, and the test-only `RawFrame::Fake` variant.

## Integration Points
Included by `std/src/backtrace.rs` under `#[cfg(test)]`. These tests guard internal formatting expectations without requiring real platform backtrace capture.

## Risks
The tests assert exact pretty-format strings, so intentional formatting changes require updates. Fake frames bypass backend behavior and do not validate real symbolization.

## Test/Build Signals
Running std unit tests executes these cases. Passing tests indicate stable debug formatting and trait marker coverage for `Backtrace`.
