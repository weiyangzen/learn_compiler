# Research: sources/rust/src/tools/clippy/clippy_lints/src/octal_escapes.rs

## Purpose
Warns when string, byte-string, or C-string literals contain sequences like `\033` that look like C-style octal escapes but are parsed by Rust as `\0` followed by digits.

## Important APIs/data structures
`OCTAL_ESCAPES` is an early lint. It inspects AST literal tokens, computes source spans for suspicious byte sequences, and uses `SpanData` to build diagnostics for just the escape text.

## Control flow
`check_expr` filters to string-like literal kinds outside external macros. It scans the cooked literal symbol bytes for backslash, zero, and following octal digits, computes the original source span offset, verifies source text still matches, then emits two suggestions: a hex escape for intended octal and an explicit `\x00` sequence for intended null plus digits.

## Dependencies
Uses rustc AST literal kinds, early lint APIs, source text checking, byte-position arithmetic, and Clippy diagnostic helpers.

## Integration points
Runs early because it needs literal-token source details that later HIR does not preserve well, and it cannot generally inspect already-expanded format strings.

## Risks
The intended meaning is ambiguous, so suggestions are `MaybeIncorrect`. Escape processing and macro involvement can make source spans unreliable, hence the final source-text check.

## Test/build signals
Tests should cover string, byte string, C string, one- and two-digit octal-looking tails, non-octal digits, macros, raw strings, and both suggestion variants.
