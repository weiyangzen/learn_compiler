# Research: sources/rust/src/tools/clippy/clippy_lints/src/float_literal.rs

## Purpose
Defines `EXCESSIVE_PRECISION` and `LOSSY_FLOAT_LITERAL`, detecting float literals that either specify more precision than the target type preserves or whole-number float literals that lose exactness.

## Important APIs/Data Structures
`FloatLiteral` stores `const_literal_digits_threshold`. Helpers include `max_digits`, `count_digits`, `FloatFormat`, and `maybe_let_stmt`.

## Control Flow
`check_expr` targets float literals whose inferred type is `f32` or `f64`; `f16`/`f128` are skipped until parsing support is available. It counts significant digits, parses to the typed float, formats the rounded value in the original notation, skips infinities, lints whole-number loss separately, and suppresses excessive-precision constants above threshold when used as const/static items.

## Dependencies
Uses rustc literal AST kinds, HIR expression types, Clippy numeric literal formatting, expression use-site detection, and diagnostics with suggestions.

## Integration Points
Runs as a late expression lint and uses Clippy configuration for constant precision policy.

## Risks
String formatting of floats is nuanced, especially suffixes, underscores, scientific notation, and unsuffixed whole-number suggestions needing `.0`.

## Test/Build Signals
Tests should cover suffixed and unsuffixed `f32`/`f64`, scientific notation, underscores, negative literals, whole-number precision loss, const/static threshold suppression, let-statement notes, infinities, and skipped `f16`/`f128`.
