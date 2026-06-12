# Research: sources/rust/src/tools/clippy/clippy_lints/src/byte_char_slices.rs

## Purpose
This file implements `BYTE_CHAR_SLICES`, which rewrites byte-character arrays or borrowed slices such as `&[b'H', b'i']` into byte string syntax such as `b"Hi"`.

## Important APIs/data structures
`ByteCharSlice` is registered as a late lint pass. `is_byte_char_slices` returns whether the original expression had an explicit shared reference plus the spans of the byte-char literals used to construct the replacement. Suggestions are built with `Sugg`, `snippet_with_applicability`, and span utilities.

## Control flow
`check_expr` ignores macro expansion and asks `is_byte_char_slices` whether the expression is a byte-char slice candidate. The helper unwraps an optional shared borrow, avoids re-linting an array already covered by a borrowed parent, requires an array of byte-character literals, and rejects spans containing comments or `cfg` attributes. The diagnostic folds literal snippets into a byte string, escaping double quotes and normalizing escaped single quotes, and dereferences the suggestion when the expression was not already a slice reference.

## Dependencies
The lint depends on rustc HIR expression forms, literal kinds, borrow mutability, and Clippy source/snippet helpers for safe machine suggestions.

## Integration points
It runs as a normal `LateLintPass::check_expr` lint and relies on typeck information only to decide whether an unborrowed array has adjusted slice type and needs a dereference.

## Risks
The main risks are source reconstruction and preserving comments/configuration. The file avoids rewriting commented or cfg-decorated spans and degrades applicability when snippets are uncertain. Non-ASCII, escape syntax, and parent borrowing are important edge cases.

## Test/build signals
UI tests should check borrowed and unborrowed arrays, quote escaping, comments, `cfg` attributes, parent borrow suppression, and applicability. A build signal is that the lint compiles against current HIR literal and borrow APIs.
