# Research: sources/rust-clippy/clippy_lints/src/operators/integer_division.rs

## Purpose
Warns on integer division because it can lose precision.

## Important APIs/Data Structures
`check` tests binary `/` operations and emits `INTEGER_DIVISION` with a help note.

## Control Flow
The lint requires the operator to be division, the left operand to be integral, and the right operand to be either integral or a `NonZero` diagnostic item.

## Dependencies
Uses `MaybeDef`, `LateContext` type checking, `sym::NonZero`, and `span_lint_and_then`.

## Integration Points
Called from `operators/mod.rs` for binary expressions.

## Risks
It is a restriction lint, so many legitimate algorithms will need allows. It intentionally does not inspect whether truncation is desired.

## Test/Build Signals
Tests should include signed and unsigned integers, `NonZero` divisors, float division exclusion, and diagnostic help text.
