# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/tests/indexing.rs

## Purpose
This test verifies that `TextRange` can index both `str` and `String`.

## Important APIs/Data Structures
It imports `text_size::*`, constructs `TextRange::default()`, and indexes an empty string slice plus an empty `String`.

## Control Flow
The test relies on `Index<TextRange>` implementations from `range.rs`. The default range is `0..0`, so both indexing operations are valid for empty strings.

## Dependencies
It depends on public `text-size` re-exports.

## Integration Points
This test protects ergonomic downstream use of `&text[range]` and `&string[range]`.

## Risks
It only covers the empty-range case, not non-empty UTF-8 boundary behavior. Standard string indexing still panics for invalid byte boundaries.

## Test/Build Signals
Run with `cargo test -p text-size`. Compile or runtime failure indicates broken `Index<TextRange>` integration.
