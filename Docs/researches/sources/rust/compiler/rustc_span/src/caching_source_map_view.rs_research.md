# Research: sources/rust/compiler/rustc_span/src/caching_source_map_view.rs

## Purpose
This file provides `CachingSourceMapView`, a lightweight wrapper over `SourceMap` that caches one recent source-file line lookup. It speeds up repeated span hashing or span-to-line/column conversion when many positions fall on the same line.

## Important APIs/Data Structures
`CachingSourceMapView<'sm>` stores a borrowed `SourceMap`, the current `Arc<SourceFile>`, cached `line_bounds: Range<BytePos>`, and one-based `line_number`. Public methods are `new`, `byte_pos_to_line_and_col`, and `span_data_to_lines_and_cols`.

`file_contains` is a helper that treats non-empty source files as containing positions according to `SourceFile::contains`; empty files are excluded because they cannot produce a line/column.

## Control Flow
`new` initializes the cache to the first source file with empty bounds. `byte_pos_to_line_and_col` returns a cache hit when the position lies inside the cached line bounds. On a miss, it checks whether the cached file contains the position, finds a new file if needed, updates cached line bounds via `lookup_line` and `line_bounds`, and returns file, one-based line, and relative column.

`span_data_to_lines_and_cols` first handles the fast case where both span endpoints are within the cached line. Otherwise it ensures `lo` and `hi` are in the same non-empty source file, caches `lo` if needed, computes `hi` without caching when it is on another line, asserts endpoint bounds, and returns file plus line/column data for both ends.

## Dependencies
The file depends on `SourceMap`, `SourceFile`, `SpanData`, `BytePos`, `RelativeBytePos`, `Pos`, `Range`, and `Arc`.

## Integration Points
Span hashing and source-location consumers can use this view instead of repeatedly querying `SourceMap` directly. It relies on `SourceMap::files`, `lookup_source_file_idx`, `SourceFile::relative_position`, `lookup_line`, `line_bounds`, and `contains`.

## Risks
`new` assumes the source map has at least one file. Cache range containment is exclusive at the upper bound, so positions one past the last character of a non-newline-terminated file may miss the cache even when lookup would resolve to the last line; the comments document this as an accepted miss-only consequence. Cross-file spans return `None`.

## Test/Build Signals
There are no local tests in this file. Signals come from span hashing tests, diagnostics line/column tests, source-map tests involving empty files, cross-file spans, one-past-end positions, and performance-sensitive span hashing benchmarks.
