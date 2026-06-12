# Research: sources/rust-clippy/clippy_lints/src/unicode.rs

## Purpose
Defines `INVISIBLE_CHARACTERS`, `NON_ASCII_LITERAL`, and `UNICODE_NOT_NFC` for string and char literals.

## Important APIs/Data Structures
`Unicode` is a lint pass; helpers `check_str` and `escape` inspect literal snippets and prepare replacements.

## Control Flow
`check_expr` visits string/char literals, ignores non-local spans, then checks for invisible characters, any non-ASCII character, and non-NFC normalization. Suggestions either escape Unicode or normalize depending on which lints are allowed.

## Dependencies
Uses rustc literal AST/HIR, span-local macro checks, source snippets, `unicode_normalization::UnicodeNormalization`, and Clippy lint-allow helpers.

## Integration Points
Registered as a `declare_lint_pass!` late lint over expressions.

## Risks
The code operates on source snippets, so raw strings, escapes, and macro-origin spans need careful test coverage. Interactions between `NON_ASCII_LITERAL` and `UNICODE_NOT_NFC` affect the suggested replacement.

## Test/Build Signals
Test invisible characters, ordinary non-ASCII, decomposed Unicode, char literals, escaped strings, allowed individual lints, and macro-generated literals.
