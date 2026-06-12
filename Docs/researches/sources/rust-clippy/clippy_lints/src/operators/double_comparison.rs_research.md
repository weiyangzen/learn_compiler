# Research: sources/rust-clippy/clippy_lints/src/operators/double_comparison.rs

## Purpose
Simplifies paired comparisons over the same operands, for example `x == y || x < y` into `x <= y`.

## Important APIs/Data Structures
`check` is the only public helper. It maps combinations of outer `&&`/`||` and inner comparison operators to a replacement operator.

## Control Flow
The function requires both sides of the outer expression to be binary comparisons with equal left and right subexpressions. It then selects a simpler operator and builds a snippet-based replacement.

## Dependencies
Uses `eq_expr_value`, `snippet_with_applicability`, `span_lint_and_sugg`, `BinOpKind`, `LateContext`, and `Span`.

## Integration Points
Called by the operator pass for every binary expression. Emits `DOUBLE_COMPARISONS`.

## Risks
Matching only exact operand order avoids unsafe rewrites but misses algebraically equivalent reordered expressions. Suggestion quality depends on snippet recovery.

## Test/Build Signals
Tests should cover all mapped operator pairs, nonmatching pairs, operand mismatch, nested macro spans, and machine-applicable suggestion text.
