# Research: sources/rustfmt/src/sort.rs

## Purpose
This file implements the Rust style-guide version-sort comparison for identifiers.

## Important APIs/Data Structures
`VersionChunkIter` splits an identifier into `VersionChunk`s: underscores, string chunks, and numeric chunks with value/source/leading-zero count. `MoreLeadingZeros` records tie-breaking state. `version_sort` is the public comparator.

## Control Flow
`version_sort` zips chunk iterators with `zip_longest`. Underscores sort before other chunks; strings compare lexically; numbers compare by numeric value and defer leading-zero tie-breaking until all chunks compare equal. If one side has more chunks, the longer identifier sorts later.

## Dependencies
It depends on `itertools` for `EitherOrBoth` and `Itertools`.

## Integration Points
`reorder.rs` uses `version_sort` for module and extern-crate ordering in newer style editions. Other ordering code can reuse it for style-guide compliant identifier sorting.

## Risks
Only ASCII digits are numeric chunks; other Unicode digits remain part of string chunks. Numeric chunks parse to `usize`, so extremely large numeric substrings fail to parse and stop producing numeric chunks. Leading-zero handling is intentionally deferred and can be non-obvious.

## Test/Build Signals
Embedded tests cover chunk parsing, underscores, ASCII/non-ASCII digits, leading zeros, mixed case, numeric ordering, and a large style-guide example ordering.
