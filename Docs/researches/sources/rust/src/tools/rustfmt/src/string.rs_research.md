# Research: sources/rust/src/tools/rustfmt/src/string.rs

## Purpose
This file formats and wraps string-like text, including string literals and comment text, using Unicode grapheme-aware line breaking.

## Important APIs/data structures
`StringFormat` describes opener, closer, per-line prefix/suffix, shape, trim policy, and config. `rewrite_string` is the entry point. Internal `SnippetState` records whether a break ended a line, reached an input newline, or consumed the rest of input.

## Control flow
`rewrite_string` strips escaped line continuations, splits text into graphemes, repeatedly checks whether the rest fits, and otherwise calls `break_string`. Break decisions prefer whitespace, then punctuation, then forward search, while preserving URLs and avoiding breaks inside `::` type paths.

## Dependencies
It depends on `regex`, `unicode-segmentation`, `unicode-properties`, `Config`, `Shape`, Unicode width utilities, and `wrap_str`.

## Integration points
Comment formatting and string literal rewriting use this to enforce line width while preserving indentation and line prefixes such as `//`.

## Risks
Line breaking is heuristic rather than full UAX 14. URL detection is simple substring logic. Grapheme width, CRLF handling, trimming, and line prefixes can interact in edge cases.

## Test/build signals
Embedded tests cover whitespace, punctuation, URLs, blank lines, trim behavior, comments, newlines, and type-path punctuation. Broader signals include long string/comment formatting tests with Unicode text.
