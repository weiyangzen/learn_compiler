# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/integer_division.rs

## Purpose

Implements the restriction lint for integer division that may silently discard remainders.

## Important APIs/Data Structures

`check` inspects binary division expressions and emits INTEGER_DIVISION when the left operand is integral and the right operand is integral or `NonZero`.

## Control Flow

The function filters to `/`, gets operand types from type checking, accepts integral left operands, accepts integral or diagnostic `NonZero` right operands, and emits a help note suggesting floats when precision loss is unintended.

## Dependencies

Depends on rustc HIR `BinOpKind`, type-check results, diagnostic-item lookup for `NonZero`, and Clippy diagnostics.

## Integration Points

Called by `Operators::check_expr` for every binary expression. It is independent from `integer_division_remainder_used`, which restricts both division and remainder for timing-sensitive contexts.

## Risks

This is intentionally broad because it is a restriction lint. It does not inspect surrounding algorithms or constant divisibility.

## Test/Build Signals

Signals include UI tests for integer `/`, `NonZero` divisors, float division exclusions, and diagnostic help text.
