# Research: sources/rust-clippy/clippy_lints/src/manual_rotate.rs

## Purpose
Implements `MANUAL_ROTATE`, replacing bit-shift rotation expressions with `rotate_left` or `rotate_right`.

## Important APIs/Data Structures
`ShiftDirection` models left and right shifts and formats to the target method name. `parse_shift` extracts direction, shifted expression, and shift amount.

## Control Flow
`check_expr` matches `|` or `+` combining two opposite shifts of the same integer expression. It obtains integer bit width from type checking. If both amounts are constants that sum to bit width, it selects the smaller direct amount. Otherwise it recognizes dynamic forms such as `bit_width - s` or `(bit_width - 1) ^ s`. It emits `expr.rotate_left/right(amount)`.

## Dependencies
Uses HIR binary matching, constant evaluation, expression equality, integer type bit widths, and `Sugg` snippets.

## Integration Points
Standalone late lint over expressions. It integrates with Rust integer type metadata for signed and unsigned integer widths.

## Risks
Currently only constant-width complementary shifts or specific dynamic complement formulas are recognized. Other valid rotation identities are missed by design.

## Test/Build Signals
Tests should cover `|` and `+`, left/right direction selection, constant and dynamic complement forms, signed/unsigned integers, non-integer suppression, and parenthesized snippets.
