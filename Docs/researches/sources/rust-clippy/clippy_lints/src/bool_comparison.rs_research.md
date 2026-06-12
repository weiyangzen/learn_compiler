# Research: sources/rust-clippy/clippy_lints/src/bool_comparison.rs

## Purpose

`bool_comparison.rs` implements `BOOL_COMPARISON`, simplifying binary comparisons involving booleans and boolean literals.

## Important APIs/Data Structures

The pass is `BoolComparison`. Important helpers are `check_comparison`, `suggest_bool_comparison`, and `fetch_bool_expr`. It uses `Sugg` to build parenthesized and negated source expressions.

## Control Flow

`check_expr` skips expanded expressions, then looks for binary operations where both sides type as bool and neither side is from a `cfg` expansion. Equality and inequality against `true` or `false` become direct or negated expressions. Boolean ordering comparisons such as `<` and `>` are also simplified, including non-literal bool-vs-bool forms into conjunction expressions.

## Dependencies

Dependencies include Clippy diagnostics, `Sugg`, expansion checks, block peeling, rustc HIR binary operators and expressions, and `Applicability`.

## Integration Points

This standalone late lint pass handles ordinary HIR expressions, complementing macro-specific linting in `bool_assert_comparison.rs` and expression minimization in `booleans.rs`.

## Risks

Risks are readability and precedence in generated suggestions. Macro-generated `cfg!` style expressions are skipped to avoid confusing diagnostics. Non-literal ordering simplifications are more complex and depend on `Sugg` precedence handling.

## Test/Build Signals

Build signals are successful late lint registration. UI tests should cover `==`, `!=`, `<`, `>`, literals on both sides, both-nonliteral ordering comparisons, blocks around literals, macro-expanded cfg cases, and suggestion applicability.
