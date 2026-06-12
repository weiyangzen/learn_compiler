# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/const_comparisons.rs

## Purpose

Finds `&&` chains where the same expression is compared against two constants and one side is redundant or the combined condition is impossible.

## Important APIs/Data Structures

`check` receives an `&&` binary expression from the operator pass. `comparison_to_const` normalizes comparisons into expression-vs-constant form. `CmpOp` and `CmpOpDirection` model ordered comparisons and direction reversal.

## Control Flow

The lint accepts only `&&`, requires both sides to be comparisons with exactly one constant operand, verifies both compare the same side-effect-free expression and compatible types, then compares the constants. Same-direction comparisons produce REDUNDANT_COMPARISONS; incompatible opposite-direction comparisons produce IMPOSSIBLE_COMPARISONS.

## Dependencies

Uses `ConstEvalCtxt`, `Constant::partial_cmp`, `SpanlessEq`, rustc `TypeckResults`, `Ordering`, snippets, and `span_lint_and_note`.

## Integration Points

Called by `Operators::check_expr` for every binary expression. Its lint declarations live in `operators/mod.rs` and it complements `double_comparison` by reasoning about constant bounds.

## Risks

The analysis requires side-effect-free repeated expressions and comparable constants, so it intentionally misses complex cases. Equal inclusive bounds are skipped because `double_comparison` covers that shape.

## Test/Build Signals

UI tests should exercise impossible ranges, redundant lower/upper bounds, yoda conditions, equal constants, side-effecting expressions, and mixed constant types.
