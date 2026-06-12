# Research: sources/rustfmt/src/source_map.rs

## Purpose
This file defines extension traits for span and line-range utilities over rustfmt's snippet provider and parse session types.

## Important APIs/Data Structures
`SpanUtils` provides methods to find byte positions before or after the first or last uncommented occurrence of a needle inside a span. `LineRangeUtils` defines `lookup_line_range` for mapping spans to line ranges.

## Control Flow
The `SpanUtils for SnippetProvider` implementation reads the span snippet, uses `FindUncommented` to locate needles, and converts offsets into `BytePos`. Non-optional methods panic with the bad snippet when a needle is not found.

## Dependencies
It depends on rustc spans, line-range config, comment search utilities, and `SnippetProvider`.

## Integration Points
Pattern, expression, item, and list formatting use these helpers to preserve comments between syntactic tokens and compute spans around delimiters. `ParseSess` implements `LineRangeUtils` in `parse/session.rs`.

## Risks
The methods are byte-position based and assume the needle exists in the uncommented source text. `span_before_last` subtracts one byte from the cumulative offset after adding needle length, so misuse with empty needles would be invalid. Panics are intentional for bad formatter span assumptions.

## Test/Build Signals
No unit tests are embedded. Signals include formatting with commented-out delimiters, missing token spans, multi-byte text around tokens, and line-range consumers.
