# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/range_mapper.rs

## Purpose
This file defines a compact mapper between generated/target text ranges and original/source text ranges. It is used when building transformed text while preserving enough range information to map later results back to source.

## Important APIs/data structures
`RangeMapper` owns a target text buffer and a vector of `(target_range, Option<source_range>)` mappings. `add` appends text with a source range of equal length. `add_unmapped` appends text that cannot be mapped back. `take_text` extracts the accumulated target text. `map_range_up` maps target ranges to source ranges. `map_offset_down` maps a source offset back into target text.

## Control flow
Appending computes the target range from current buffer length and stores an optional source range with matching length. Upmapping uses `stdx::equal_range_by` to locate target segments intersecting the query range, intersects each segment, skips unmapped entries, and translates by start-offset difference. Downmapping linearly searches mapped source ranges because fixture files usually contain few segments.

## Dependencies
The module depends on `syntax::{TextRange, TextSize}` and `stdx::equal_range_by`.

## Integration points
`ra_fixture.rs` uses this mapper to relate trimmed fixture text back to raw string literal content and vice versa. Any code that produces transformed text from source slices can reuse the same pattern.

## Risks
`add` asserts equal target/source lengths, so callers must account for replacements with different lengths as unmapped or split mappings. `map_range_up` unwraps intersection after range matching; correctness depends on `equal_range_by` and non-overlapping ordered mappings. `map_offset_down` is intentionally linear.

## Test/build signals
There are no local tests. Behavior is indirectly tested by fixture upmapping/downmapping features.
