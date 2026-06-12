# Research: sources/rust/src/tools/clippy/clippy_lints/src/time_subtraction.rs

## Purpose

Implements `MANUAL_INSTANT_ELAPSED` and `UNCHECKED_TIME_SUBTRACTION` for `std::time::Instant` and `Duration` subtraction.

## Important APIs/Data Structures

`UncheckedTimeSubtraction` stores MSRV. Helpers detect `Instant::now()`, chained time subtraction, time diagnostic names, suggestion formatting, and constant evaluation of `Duration` constructors into real `std::time::Duration` values.

## Control Flow

`check_expr` handles binary `-` and method-call `sub`. For `Instant::now() - instant`, it suggests `instant.elapsed()`. For `Instant - Duration` and `Duration - Duration`, it suggests `checked_sub(...).unwrap()` when MSRV permits. If both durations are const-evaluable and the subtraction is known safe, it suppresses the lint; if known to underflow, it emits a note-only warning.

## Dependencies

Depends on HIR binary and method calls, type diagnostic names, `ConstEvalCtxt`, MSRV `TRY_FROM`, Clippy `Sugg`, and rustc constant values.

## Integration Points

Runs late so it can inspect time types and resolved `Sub` method calls. It integrates with const-eval to reduce false positives for known non-underflowing duration subtraction.

## Risks

Suggestions with `.unwrap()` preserve panic behavior but may not be the desired error handling. Chained subtraction avoids suggestions because a local rewrite can be ambiguous. Newer `Duration` constructors require ongoing symbol maintenance.

## Test/Build Signals

Tests should cover `Instant::now() - prev`, `prev - duration`, duration-duration underflow and non-underflow constants, method `sub`, chained subtraction, MSRV gating, macros, and constructor variants.
