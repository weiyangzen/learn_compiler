# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/manual_is_multiple_of.rs

## Purpose

Detects manual unsigned divisibility checks such as `x % y == 0` and suggests `.is_multiple_of()` when MSRV permits.

## Important APIs/Data Structures

`check` is the entry point. `uint_compare_to_zero` identifies comparisons between a remainder expression and zero. `deref_sugg` dereferences reference divisors in suggestions.

## Control Flow

The lint first checks the MSRV gate, extracts a nonzero operand from `== 0`, `!= 0`, `> 0`, or reversed forms, verifies that the operand is a `%` expression over unsigned operands with a certain type, and emits either `x.is_multiple_of(y)` or `!x.is_multiple_of(y)`.

## Dependencies

Depends on Clippy MSRV constants, integer-constant detection, type-certainty checks, HIR binary expressions, `Sugg`, and diagnostics.

## Integration Points

Called by `Operators::check_expr` using the pass's configured MSRV. It shares `%` expressions with modulo lints but targets a higher-level idiom.

## Risks

Only unsigned integer remainder comparisons are handled because the method's availability and semantics are type-specific. Type uncertainty and references can suppress or alter suggestions.

## Test/Build Signals

Signals include UI tests for equality/inequality/reversed comparisons, unsigned-only matching, reference divisors, MSRV gating, and type-inference uncertain cases.
