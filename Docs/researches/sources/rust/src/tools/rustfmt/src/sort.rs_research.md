# Research: sources/rust/src/tools/rustfmt/src/sort.rs

## Purpose
This file implements rustfmt's version-aware identifier sorting algorithm used by newer style editions.

## Important APIs/data structures
`VersionChunkIter` tokenizes identifiers into `VersionChunk::Underscore`, `VersionChunk::Str`, and `VersionChunk::Number`. Numeric chunks store parsed value, leading-zero count, and source text. `MoreLeadingZeros` records tie-breaking state.

## Control flow
`version_sort` zips chunk iterators with `zip_longest`, compares underscores before other chunks, compares string chunks lexically, compares numbers by numeric value, and uses leading-zero count as a final tie breaker when numeric values match.

## Dependencies
It depends on `itertools::EitherOrBoth` and `Itertools`.

## Integration points
`reorder.rs` uses `version_sort` for modules and extern crates in newer style editions; import sorting may also use this ordering through related sort paths.

## Risks
Only ASCII digits are numeric chunks; other Unicode digits stay in string chunks. Numeric chunks parse into `usize`, so extremely large numbers fall back by failing chunk parsing and ending iteration for that numeric parse.

## Test/build signals
Embedded tests cover chunking, underscores, leading zeros, mixed case, numeric ordering, non-ASCII digits, and style-guide examples.
