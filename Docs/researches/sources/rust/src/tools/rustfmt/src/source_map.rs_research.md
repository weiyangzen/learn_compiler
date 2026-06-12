# Research: sources/rust/src/tools/rustfmt/src/source_map.rs

## Purpose
This file defines utility traits for span and line-range lookups over rustfmt's snippet provider and parse session source map.

## Important APIs/data structures
`SpanUtils` provides methods to find byte positions before or after a needle inside a span, including last occurrence variants. `LineRangeUtils` abstracts conversion from a span to a line range.

## Control flow
The `SnippetProvider` implementation obtains the span snippet, searches with `FindUncommented`, and converts byte offsets back into `BytePos`. Required methods panic on missing needles; optional methods return `None`.

## Dependencies
It depends on `rustc_span::{BytePos, Span}`, `FindUncommented`, `LineRange`, and `SnippetProvider`.

## Integration points
Many rewrite paths use these helpers to locate delimiters, operators, attributes, and separators while preserving comments and exact source spans. `ParseSess` implements `LineRangeUtils` in `parse/session.rs`.

## Risks
The helpers assume the searched needle exists in uncommented source when using non-optional variants. Panics indicate inconsistent spans or syntax assumptions. Byte offsets must remain valid UTF-8 boundaries as derived from Rust string search.

## Test/build signals
Signals include formatting tests involving comments near delimiters, span lookup panics, file-line range behavior, and code with repeated tokens where first versus last occurrence matters.
