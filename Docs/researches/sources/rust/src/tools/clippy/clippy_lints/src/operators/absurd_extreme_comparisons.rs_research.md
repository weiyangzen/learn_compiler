# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/absurd_extreme_comparisons.rs

## Purpose
Detects comparisons involving a primitive type's minimum or maximum value where the comparison is always true, always false, or equivalent to equality.

## Important APIs/data structures
This operator helper exposes `check` for the parent operators lint. `ExtremeExpr` records whether an expression is a minimum or maximum. `AbsurdComparisonResult` describes the diagnostic conclusion.

## Control flow
`check` delegates to `detect_absurd_comparison`, then emits a help message naming the extreme operand. Detection requires both sides to have the same type, skips casts between fixed-size and target-size integers, normalizes the comparison relation, const-evaluates both sides, and matches `<` or `<=` cases against known primitive extremes.

## Dependencies
Uses Clippy comparison normalization, constant evaluation, integer bit-width helpers, `clip`/`unsext`, type utilities for `isize`/`usize`, and rustc HIR binary operators.

## Integration points
Integrated from the broader `operators` module through `ABSURD_EXTREME_COMPARISONS`, not as an independent lint pass.

## Risks
Only primitive constant extremes are considered. Target-pointer-width casts are skipped because their values are platform dependent. Equality and inequality are intentionally ignored except for the inequality-impossible conclusion from `<=`.

## Test/build signals
Tests should cover signed and unsigned min/max, bool extremes, normalized operand order, target-size casts, non-constant operands, and diagnostic help text.
