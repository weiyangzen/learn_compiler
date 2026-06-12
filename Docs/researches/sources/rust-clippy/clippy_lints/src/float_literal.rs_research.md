# Research: sources/rust-clippy/clippy_lints/src/float_literal.rs

## Purpose
Implements `EXCESSIVE_PRECISION` and `LOSSY_FLOAT_LITERAL`, warning on float literals that contain more precision than the target type preserves or whole-number float literals that round unexpectedly.

## Important APIs/Data Structures
`FloatLiteral` stores `const_literal_digits_threshold`. Helpers include `max_digits`, `count_digits`, `FloatFormat`, and `maybe_let_stmt`. It uses `numeric_literal::format` for suggestions.

## Control Flow
`check_expr` matches float literal expressions and reads the inferred float type. It skips f16/f128 because parsing support is incomplete. For f32/f64 it parses the literal, preserves normal/exponent display style, detects infinity, then handles two cases: whole literals without exponent that round to a different integer part produce `LOSSY_FLOAT_LITERAL`; non-whole literals with more digits than supported and a shorter formatted value produce `EXCESSIVE_PRECISION`. Large constant/static literals above the configured threshold are exempt.

## Dependencies
Depends on Clippy config, numeric-literal formatting helpers, expression-use-site detection, rustc AST literal kinds, and rustc typeck.

## Integration Points
The pass uses both syntactic suffix information and inferred type. It may suggest adding `.0` when replacing an unsuffixed whole float to avoid turning it into an integer literal.

## Risks
String formatting differences can affect suggestions. Const/static threshold logic assumes long literals in constants are intentional precision documentation.

## Test/Build Signals
Tests should cover f32/f64 precision, lossy whole floats, suffixes and unsuffixed literals, exponent notation, underscores, infinities, f16/f128 skip behavior, constants above threshold, and let-statement notes.
