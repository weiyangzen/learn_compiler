# Research: sources/rust-clippy/clippy_utils/src/source.rs

## Purpose
This file provides source text and span manipulation utilities for diagnostics and suggestions. It converts spans and byte ranges into snippets, adjusts indentation, handles macro contexts, and builds small source-derived transformations.

## Important APIs/data structures
`HasSession` abstracts `Session` access for `Session`, `TyCtxt`, `EarlyContext`, and `LateContext`. `SpanRange`, `IntoSpan`, and `SpanRangeExt` offer conversions and range operations. `SourceText` and `SourceFileRange` wrap accessible source slices. Public helpers include `snippet`, `snippet_opt`, `snippet_with_applicability`, `snippet_with_context`, `snippet_block`, `expr_block`, `trim_span`, `walk_span_to_context`, `reindent_multiline`, `str_literal_to_char_literal`, and indentation utilities.

## Control flow
Source extraction first maps span byte positions to one `SourceFile`, ensures source availability, then slices by file-relative byte range. Applicability-aware snippets downgrade macro spans or placeholder fallbacks. Macro-context snippets walk hygiene chains to recover call-site text. Whitespace expansion and trimming operate through `map_range`, with lexer checks to avoid moving text across line comments or unterminated tokens unsafely.

## Dependencies
The module depends on `rustc_span` source maps, spans, hygiene, syntax contexts, `rustc_lexer`, `rustc_errors::Applicability`, rustc AST/HIR literal and expression data, and lint contexts.

## Integration points
Nearly every lint suggestion can use these helpers to obtain user-written code, maintain applicability, and format replacement blocks. `sugg.rs` builds on these functions for expression suggestions.

## Risks
Span-to-source lookup can fail for synthetic, external, macro-generated, or malformed spans. Byte slicing assumes valid boundaries returned by rustc source maps. Macro-context recovery is conservative and may downgrade applicability. The comment-aware leading-whitespace logic uses partial lexing and documents cases where lexing a slice can be imperfect.

## Test/build signals
The file contains unit tests for `reindent_multiline`. Wider validation comes from Clippy UI tests that verify suggestion text and applicability across regular source, macros, blocks, and string literal conversions.
