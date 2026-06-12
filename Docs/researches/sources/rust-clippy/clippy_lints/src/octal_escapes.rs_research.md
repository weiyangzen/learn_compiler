# Research: sources/rust-clippy/clippy_lints/src/octal_escapes.rs

## Purpose
Warns when string, byte-string, or C-string literals contain Rust `\0` escapes followed by octal digits, which can look like C-style octal escapes.

## Important APIs/Data Structures
Defines `OCTAL_ESCAPES`. The pass operates on early AST literals and manually computes spans for suspicious escape subsequences inside the token.

## Control Flow
`check_expr` filters to string-like literals outside external macros, determines the token prefix offset, scans literal bytes for `\0` followed by one or two octal digits, computes the exact source span, and verifies the source text still matches. It then explains that Rust does not support octal escapes and offers two suggestions: a hex escape for the octal intent or an explicit null escape plus digits.

## Dependencies
Uses rustc AST literal kinds, symbol text, byte-position span math, source-text verification, and early lint diagnostics.

## Integration Points
Runs before late linting because literal token spelling is needed; formatted macro strings are not visible in a useful form.

## Risks
Escaped token offsets are byte-based and depend on token prefix length. Macros and preprocessed format strings can hide original spelling.

## Test/Build Signals
Tests should cover `str`, `b""`, `c""`, one/two digit tails, non-octal digits, macros, raw strings, and both suggestion forms.
