# Research: sources/rust-clippy/clippy_lints/src/time_subtraction.rs

## Purpose
Implements `MANUAL_INSTANT_ELAPSED` and `UNCHECKED_TIME_SUBTRACTION`. It warns on `Instant::now() - old_instant` and unchecked subtraction involving `Instant`/`Duration`, suggesting clearer or safer alternatives.

## Important APIs/Data Structures
`UncheckedTimeSubtraction` stores `Msrv`. Helpers include `is_instant_now_call`, `is_chained_time_subtraction`, `is_time_type`, `print_manual_instant_elapsed_sugg`, `print_unchecked_duration_subtraction_sugg`, and `const_eval_duration`.

## Control Flow
`check_expr` handles both binary `-` and method calls resolving to `Sub::sub`. It classifies operand diagnostic names. `Instant::now() - instant` becomes `instant.elapsed()`. `instant - duration` and `duration - duration` become `checked_sub(...).unwrap()` when MSRV supports the required APIs. For two constant `Duration` values, it suppresses known-safe subtraction and emits a stronger underflow note for known-underflow cases.

## Dependencies
The lint depends on type diagnostic names for `Instant` and `Duration`, trait-method resolution, constant evaluation, `Duration` constructors, MSRV `TRY_FROM`, source suggestions, and syntax contexts.

## Integration Points
It integrates with Rust's time APIs and operator desugaring. It avoids suggestions for chained subtraction because wrapping each operation may change readability or semantics too much.

## Risks
`checked_sub(...).unwrap()` still panics on `None`, but it makes the unchecked point explicit. Constant evaluation only recognizes direct `Duration::from_*`/`new` constructors with locally evaluable constants.

## Test/Build Signals
No inline tests are present. UI tests should cover binary and method-call subtraction, `Instant::now`, chained subtraction suppression, constant safe/underflow durations, MSRV gating, and macro expansion filtering.
