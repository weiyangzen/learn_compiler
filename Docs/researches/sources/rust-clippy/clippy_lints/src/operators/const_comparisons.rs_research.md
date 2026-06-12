# Research: sources/rust-clippy/clippy_lints/src/operators/const_comparisons.rs

## Purpose
Detects redundant or impossible paired comparisons against constants, such as `x < 10 && x < 20` or `x > 10 && x < 5`.

## Important APIs/Data Structures
Main entry point is `check`. `comparison_to_const` normalizes yoda comparisons. `CmpOp` and `CmpOpDirection` model comparison direction and reversal.

## Control Flow
The lint only handles `&&` where both operands are binary comparisons between the same side-effect-free expression and constants of the same type. It compares constants, then emits `REDUNDANT_COMPARISONS` for same-direction comparisons or `IMPOSSIBLE_COMPARISONS` for contradictory ranges.

## Dependencies
Uses `ConstEvalCtxt::with_env`, `Constant::partial_cmp`, `SpanlessEq`, `TypeckResults`, snippets, and rustc spans.

## Integration Points
Called from `Operators::check_expr` for binary expressions. It consumes the spanned outer operator passed from the parent module.

## Risks
Only partial ordering is available for some constants, so non-comparable constants are ignored. Side-effect filtering avoids changing semantics but may miss valid cases.

## Test/Build Signals
Tests should cover yoda conditions, equal constants, inclusive and exclusive bounds, side-effecting expressions, mismatched types, and both lint IDs.
