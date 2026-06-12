# Research: sources/rust/src/tools/clippy/clippy_lints/src/misc_early/zero_prefixed_literal.rs

## Purpose
Provides the helper for `ZERO_PREFIXED_LITERAL`, warning when a decimal integer literal starts with leading zeroes.

## Important APIs/Data Structures
`check(cx, lit_span, lit_snip)` trims leading underscores and zeroes to build suggestions for decimal or octal intent.

## Control Flow
The helper emits a lint explaining the literal is decimal. It always suggests removing the confusing leading zeroes as maybe-incorrect, and suggests `0o...` as an octal form only if the literal contains no `8` or `9`.

## Dependencies
Uses `EarlyContext`, `Span`, `span_lint_and_then`, and `Applicability::MaybeIncorrect`.

## Integration Points
Called from `MiscEarlyLints::check_lit` only for nonzero integer literals that are not binary, octal, or hexadecimal and whose snippet starts with `0`.

## Risks
Suggestions represent alternative user intents, so they cannot be machine-applicable. Handling underscores is deliberately simple and depends on the parent having identified a numeric snippet.

## Test/Build Signals
Tests should cover `0123`, zero itself, literals with underscores, literals containing `8` or `9`, explicit `0o`, `0b`, `0x`, suffixes, and macro-expanded literals.
