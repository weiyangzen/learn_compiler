# Research: sources/rust/src/tools/clippy/clippy_utils/src/source.rs

## Purpose
This file provides utilities for extracting, mapping, trimming, reindenting, and contextualizing source snippets from rustc spans. It centralizes Clippy's source-map interactions and suggestion applicability downgrades for macro-expanded or unavailable source.

## Important APIs/Data Structures
- `HasSession` abstracts access to `Session` from `Session`, `TyCtxt`, `EarlyContext`, and `LateContext`.
- `SpanRange`, `IntoSpan`, and `SpanRangeExt` convert spans/ranges and add source-text mapping helpers.
- `SourceFileRange` owns an `Arc<SourceFile>` plus byte range; `SourceText` wraps accessible text and implements `Deref`, `AsRef`, `Display`, `Debug`, and indexing.
- Public snippet helpers include `snippet`, `snippet_with_applicability`, `snippet_opt`, `snippet_block`, `snippet_block_with_applicability`, `snippet_block_with_context`, and `snippet_with_context`.
- Span manipulation helpers include `first_line_of_span`, `indent_of`, `snippet_indent`, `trim_span`, `expand_past_previous_comma`, and `walk_span_to_context`.

## Control Flow
Low-level retrieval maps absolute byte positions to a single `SourceFile` and local range, rejecting malformed or cross-file spans. `SpanRangeExt` methods call these lower-level routines to retrieve text, pass file/range context to closures, or return mapped byte ranges.

Whitespace extension and trimming use source ranges plus lexer token checks to avoid pulling code across line comments or unterminated tokens in ways that would break suggestions. Snippet helpers call `span_to_snippet`, returning defaults when unavailable and downgrading `Applicability` for macro expansions or placeholder defaults. Contextual snippets walk hygiene chains to prefer macro call-site text when a span is from a child syntax context. Block snippets reindent multiline text relative to another span. `str_literal_to_char_literal` rewrites single-character string literal snippets, including raw string delimiters and escape cases.

## Dependencies
The module depends on rustc source-map, hygiene, span, lexer, AST literal, HIR expression, lint context, and error applicability APIs. It uses `Arc`, `Cow`, formatting traits, and range/index utilities from the standard library.

## Integration Points
Most Clippy diagnostics and suggestions consume this file, either directly or via `sugg.rs`. It is the main boundary between HIR spans and user-visible replacement text. `expr_block` is used when suggestions need a braced expression block while preserving unsafe-block and macro behavior.

## Risks
Source extraction can fail for generated, external, cross-file, or macro-expanded spans; callers must respect downgraded applicability. Byte-range mapping uses debug assertions for returned ranges but still relies on closure correctness. Comment-aware whitespace expansion is lexer-based on substrings, so it can be conservative or wrong for partial tokens. `str_literal_to_char_literal` slices snippet text based on delimiter assumptions and should remain aligned with Rust string literal syntax.

## Test/Build Signals
The file includes unit tests for `reindent_multiline`. Broader signals come from Clippy UI tests for suggestion text and applicability, especially macro contexts, block indentation, whitespace deletion, span trimming, and string-to-char suggestions.
