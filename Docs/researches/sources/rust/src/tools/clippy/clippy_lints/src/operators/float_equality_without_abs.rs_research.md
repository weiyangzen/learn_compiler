# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/float_equality_without_abs.rs

## Purpose

Detects approximate float equality checks that compare a subtraction directly to `f32::EPSILON`/`f64::EPSILON` style constants without taking `.abs()`.

## Important APIs/Data Structures

`check` normalizes `<` and `>` so the subtraction is on the left and the epsilon associated constant is on the right. It uses `sugg::make_assoc` to build a parenthesized subtraction suggestion.

## Control Flow

The function filters to less-than/greater-than, matches a binary subtraction expression, verifies the other side is a recognized float EPSILON associated constant, confirms both subtraction operands are floats, and suggests appending `.abs()` to the subtraction.

## Dependencies

Depends on rustc HIR paths and associated const resolution, diagnostic symbols for float EPSILON constants, `AssocOp`, Clippy `Sugg`, and diagnostics.

## Integration Points

Called from `Operators::check_expr` for binary expressions. It complements `float_cmp` by targeting a flawed attempted tolerance comparison rather than direct equality.

## Risks

It only catches direct subtraction against EPSILON and does not reason about custom epsilon constants or intentionally one-sided comparisons.

## Test/Build Signals

Signals include UI tests for `<` and `>`, all supported float EPSILON items, non-float subtraction operands, and suggestion parenthesization.
