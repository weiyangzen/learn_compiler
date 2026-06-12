# Research: sources/rust-clippy/clippy_lints/src/assertions_on_result_states.rs

## Purpose
This file implements `ASSERTIONS_ON_RESULT_STATES`, warning on `assert!(r.is_ok())` and `assert!(r.is_err())` when direct unwrap calls would produce better panic output.

## Important APIs/data structures
The pass `AssertionsOnResultStates` is a late lint pass. It uses macro utilities, result type checks, borrow/use checks, debug-implementation checks, snippet generation, and helper `type_suitable_to_unwrap`.

## Control flow
`check_expr` finds default-message `assert!` calls, matches a zero-arg method call on a `Result`, checks ownership safety for non-Copy results, chooses `unwrap` or `unwrap_err` if the opposite payload type is suitable, then suggests replacement with semicolon handling based on parent HIR node.

## Dependencies
It depends on rustc type information, `MaybeResPath`, `local_used_after_expr`, `has_debug_impl`, `is_copy`, and source snippets.

## Integration points
The lint runs after type checking and reports macro-level suggestions.

## Risks
Suggestions are constrained to avoid moving values still used later, but complex borrow/use cases remain conservative. The lint intentionally excludes custom panic messages.

## Test/build signals
UI tests should cover `is_ok`, `is_err`, references, later use, Copy and non-Copy results, unit/never payload exclusions, and block/statement suggestion forms.
