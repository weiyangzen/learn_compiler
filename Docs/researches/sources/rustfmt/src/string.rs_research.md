# Research: sources/rustfmt/src/string.rs

## Purpose
This file formats string-like text by wrapping long content, preserving significant newlines, handling Unicode graphemes, and avoiding poor breaks in URLs and Rust path-like `::` sequences.

## Important APIs/Data Structures
`StringFormat` describes opener/closer, per-line prefix/suffix, shape, trim behavior, and config. `rewrite_string` is the public formatter. Internal `SnippetState` describes line-break outcomes. Helpers include `break_string`, `detect_url`, `is_valid_linebreak`, `is_whitespace`, `is_punctuation`, and `graphemes_width`.

## Control Flow
`rewrite_string` strips escaped line breaks, splits into Unicode graphemes, then repeatedly fits or breaks the remaining text. `break_string` finds where width first overflows, prefers whitespace, avoids breaking URLs, falls back to punctuation, handles embedded line feeds, and returns the state needed for the next line.

## Dependencies
It depends on `regex`, `unicode-segmentation`, `unicode-properties`, config, shape, Unicode width utilities, and final `wrap_str` validation.

## Integration Points
Comment and string literal rewriting can configure `StringFormat` with different openers, line starts, line ends, and trim behavior. Shape and config determine max width and indentation.

## Risks
Line breaking is heuristic and explicitly not full UAX #14. Width uses Unicode grapheme widths, so byte offsets and displayed columns can diverge. URL detection is simple substring-based. Trimming behavior changes how significant whitespace is preserved around line feeds.

## Test/Build Signals
Embedded tests cover boundary breaks, whitespace/punctuation breaks, forward search, unbreakable strings, significant whitespace, embedded newlines, trailing whitespace, comment-like line starts, blank lines, URL detection, and avoiding `::` type breaks.
