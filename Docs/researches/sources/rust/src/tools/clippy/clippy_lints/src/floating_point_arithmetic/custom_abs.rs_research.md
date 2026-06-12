# Research: sources/rust/src/tools/clippy/clippy_lints/src/floating_point_arithmetic/custom_abs.rs

## Purpose
Implements the custom absolute-value pattern for `SUBOPTIMAL_FLOPS`, replacing if/else sign checks with `.abs()` or `-.abs()`.

## Important APIs/Data Structures
Helpers include `is_testing_positive`, `is_testing_negative`, `is_zero`, and `are_negated`. They compare condition operands and branch bodies using constant evaluation and value equality.

## Control Flow
`check` recognizes an `if` with an else branch, peels block bodies, confirms the two bodies are negations of the same expression, then determines from the condition whether the positive or negative branch corresponds to absolute value. It emits a suggestion using `Sugg`.

## Dependencies
Uses `ConstEvalCtxt`, `eq_expr_value`, `higher::If`, `peel_blocks`, HIR binary/unary expressions, and `span_lint_and_sugg`.

## Integration Points
Called by `floating_point_arithmetic/mod.rs` for non-method expressions outside const contexts and outside no-std gating.

## Risks
Pattern matching is intentionally narrow and depends on syntax contexts matching. It must avoid changing branch semantics when conditions do not directly test the same expression against zero.

## Test/Build Signals
Tests should include `<`, `<=`, `>`, `>=`, zero on either side, positive and negative branch order, block-wrapped expressions, nonmatching expressions, and macro/context mismatches.
