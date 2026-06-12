# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_rotate.rs

## Purpose
Detects manual integer bit rotations written with complementary shifts and `|` or `+`, and suggests `rotate_left` or `rotate_right`.

## Important APIs/Data Structures
`MANUAL_ROTATE` is implemented by `ManualRotate`. `ShiftDirection` represents left and right shifts and formats as the target method name. `parse_shift` extracts a shift direction, shifted expression, and amount.

## Control Flow
`check_expr` looks for `(x << a) | (x >> b)` or equivalent addition, requiring opposite shift directions and equivalent shifted receivers. It obtains the integer bit width, then accepts either constant shift amounts summing to bit width or symbolic forms like `bit_width - s` and `(bit_width - 1) ^ s`. The simpler amount side determines the rotate direction and argument.

## Dependencies
Uses HIR binary matching, `ConstEvalCtxt`, `Constant::Int`, `eq_expr_value`, rustc integer type widths, and Clippy suggestion rendering.

## Integration Points
This standalone late expression lint relies on type information to avoid non-integer shifts and on source snippets to preserve the receiver and amount.

## Risks
Only constant or specific symbolic complementary amounts are supported. It does not analyze overflow or masking beyond standard rotate equivalence. The `+` operator is accepted because it is sometimes used where shifted bit ranges do not overlap.

## Test/Build Signals
Tests should cover left and right rotations, both operand orders, `|` and `+`, symbolic `bit_width - s`, XOR-style formulas, mismatched receivers, non-integer types, and non-complementary shift amounts.
