# Research: sources/rust/src/tools/clippy/clippy_lints/src/unicode.rs

## Purpose
This pass checks string and character literals for invisible characters, non-ASCII literal text, and non-NFC Unicode normalization.

## Important APIs/Data Structures
The `Unicode` lint pass declares `INVISIBLE_CHARACTERS`, `NON_ASCII_LITERAL`, and `UNICODE_NOT_NFC`. Helpers are `escape`, which converts non-ASCII chars to Unicode escapes, and `check_str`, which performs all string checks for a literal span/HIR ID.

## Control Flow
`check_expr` finds string and char literals and passes their literal span to `check_str`. `check_str` skips nonlocal spans, reads the snippet, emits invisible-character replacement suggestions, emits non-ASCII replacement suggestions, and, when non-ASCII linting is allowed, emits NFC-normalization suggestions for decomposed text.

## Dependencies
It depends on Clippy source snippets, macro locality checks, lint allow checks, `unicode_normalization::UnicodeNormalization`, rustc literal HIR/AST kinds, and diagnostic suggestions.

## Integration Points
This is a standalone `LateLintPass`. It coordinates between `NON_ASCII_LITERAL` and `UNICODE_NOT_NFC`: if NFC linting is active, the non-ASCII escape suggestion normalizes before escaping.

## Risks
Using snippets means the check includes literal delimiters/escapes as source text, so behavior depends on exact span contents. The invisible-character list is explicit and may not cover every confusing code point.

## Test/Build Signals
Tests should cover string and char literals, local versus macro spans, zero-width space, soft hyphen, word joiner, non-ASCII text, NFC and non-NFC sequences, and lint allow combinations. Build risk is low outside dependency/API changes.
