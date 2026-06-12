# Research: sources/rust-clippy/clippy_lints/src/operators/float_equality_without_abs.rs

## Purpose
Finds tolerance checks like `(a - b) < f32::EPSILON` that forgot to take the absolute value of the difference.

## Important APIs/Data Structures
`check` matches `<` and `>` comparisons. It uses `AssocOp` and `sugg::make_assoc` to construct a parenthesized subtraction suggestion.

## Control Flow
The function normalizes `>` by swapping sides, requires a subtraction on the comparison left side, requires an associated float epsilon constant on the right, verifies both subtraction operands are floats, and suggests adding `.abs()`.

## Dependencies
Uses HIR path resolution, diagnostic names for float epsilon constants, type inspection, `Sugg`, and `span_lint_and_then`.

## Integration Points
Called from the operator pass for every binary expression and emits `FLOAT_EQUALITY_WITHOUT_ABS`.

## Risks
The suggestion is marked maybe incorrect because one-sided error checks may be intentional. It only recognizes associated epsilon constants.

## Test/Build Signals
Tests should cover `<`, `>`, all float epsilon symbols, non-float operands, already-absolute expressions, and suggestion formatting around subtraction precedence.
