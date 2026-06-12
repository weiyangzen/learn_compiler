# Research: sources/rust-clippy/clippy_lints/src/methods/useless_nonzero_new_unchecked.rs

## Purpose
Detects `NonZero*::new_unchecked` in const contexts where `NonZero*::new(...).unwrap()` is now const-safe.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the call expression, function expression, arguments, and MSRV.

## Control Flow
The check recognizes type-relative `new_unchecked` on `NonZero` types, requires an always-const context and MSRV support for const unwrap, and builds a safe replacement. If the unsafe block only wraps this expression, it suggests replacing the block; otherwise it suggests replacing the expression and notes the unsafe context may no longer be needed.

## Dependencies
Uses const-context detection, MSRV, type diagnostic items, HIR block inspection, snippets, and diagnostics.

## Integration Points
Emits `USELESS_NONZERO_NEW_UNCHECKED` for function-call candidates.

## Risks
The replacement still panics at compile time for zero inputs, whereas `new_unchecked` is UB if the invariant is false. The lint is scoped to const contexts where `unwrap` is available.

## Test/Build Signals
Tests should include const contexts, non-const contexts, standalone unsafe blocks, larger unsafe blocks, MSRV-disabled cases, and non-NonZero types.
