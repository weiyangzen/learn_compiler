# Research: sources/rust-clippy/clippy_lints/src/transmute/transmuting_null.rs

## Purpose
Implements `TRANSMUTING_NULL`, warning when a known null pointer is transmuted into a reference.

## Important APIs/Data Structures
`check` receives the transmute expression, argument expression, and destination type; `LINT_MSG` centralizes the diagnostic text.

## Control Flow
It first requires a reference destination, then recognizes null sources from constant evaluation, integer-zero pointer casts, `ptr::null`, `ptr::without_provenance(_mut)(0)`, simple blocks, and const blocks by recursively checking the inner expression.

## Dependencies
Uses `ConstEvalCtxt`, `Constant::RawPtr`, `is_integer_const`, diagnostic item resolution, HIR expression forms, and `span_lint`.

## Integration Points
Called from the transmute lint suite after type checking; returns whether a diagnostic was emitted.

## Risks
It intentionally matches only known null expressions and may miss more complex constant construction. Recursion over blocks must avoid treating unrelated block effects as proof of nullness.

## Test/Build Signals
UI tests should include constants resolving to null, casts from zero, `ptr::null`, provenance constructors, const blocks, regular blocks, and non-reference targets. Build signal is availability of pointer diagnostic items.
