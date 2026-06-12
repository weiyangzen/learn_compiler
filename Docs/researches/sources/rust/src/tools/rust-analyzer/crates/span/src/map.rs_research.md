# Research: sources/rust/src/tools/rust-analyzer/crates/span/src/map.rs

## Purpose
This file provides span maps that translate between text positions/ranges and span metadata. It supports generated macro files and real source files.

## Important APIs and Data Structures
`SpanMap` stores sorted `(end_offset, Span)` pairs plus optional `matched_arm`. `RealSpanMap` stores an editioned file ID, sorted `(offset, ErasedFileAstId)` anchor pairs, and file end offset.

## Control Flow
`SpanMap::push` appends ordered entries and `finish` validates order. Lookup APIs find spans at offsets, spans for ranges, and ranges matching or containing a span. `merge` replaces a range with another map, shifts following offsets, inserts new spans, sorts, and clears matched-arm info. `RealSpanMap::span_for_range` finds the nearest preceding anchor and returns a root-context span relative to it.

## Dependencies
It depends on `stdx::always`, `itertools::tuple_windows`, and local span types. It uses `TextSize` arithmetic and `TextRange` range operations.

## Integration Points
Macro expansion uses `SpanMap` for bidirectional source/generated mapping. Real files use `RealSpanMap` to convert absolute ranges into anchored spans.

## Risks
Offsets must remain strictly sorted; incorrect ordering breaks partition-point lookup. `spans_for_range` has a FIXME noting possible wrong end behavior. Merge arithmetic must preserve ranges across replacement size changes. Async drop uses a global background dropper thread.

## Test/Build Signals
Build verifies API contracts and `always!` order checks in debug/test runs. Integration validation comes from macro mapping, diagnostics, and LSIF/LSP tests that rely on accurate spans.
