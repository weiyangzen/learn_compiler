# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/manual_midpoint.rs

## Purpose

Detects `(a + b) / 2` patterns that manually implement midpoint and can overflow before division.

## Important APIs/Data Structures

`check` filters division by integer or float literal two. `add_operands` extracts the two operands of a single addition. `is_midpoint_implemented` gates suggestions by operand type and MSRV.

## Control Flow

The lint ignores macro-expanded operands, requires the dividend to be exactly one addition, rejects nested additions and `(_ + 1) / 2` div-ceil-like shapes, checks equal adjusted operand types, verifies midpoint support, and suggests `<ty>::midpoint(left, right)`.

## Dependencies

Depends on Clippy MSRV constants, literal helpers, HIR expression matching, type checking, `Sugg`, and diagnostics.

## Integration Points

Called by `Operators::check_expr` with the configured MSRV. It runs before some broader arithmetic diagnostics in the same pass.

## Risks

It deliberately avoids nested additions and `+ 1` cases to reduce false positives. The emitted associated function path is type-derived and depends on display formatting of `Ty`.

## Test/Build Signals

Signals include UI tests for integer, unsigned, and float midpoint support, MSRV gates, nested additions, div-ceil exclusions, macro spans, and suggestion text.
