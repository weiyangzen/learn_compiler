# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0041_illegal_self_keyword_location.rs

## Purpose
Validation fixture for `self` used outside the first path segment.

## Important APIs/data structures
Contains `use ::self;` and `use a::self;`.

## Control flow
`validate_path_keywords` finds `self_token` and emits an error when the segment has a leading `::` or qualifier.

## Dependencies
Depends on path segment ASTs and validation tests.

## Integration points
Covers the `self` branch of path keyword validation.

## Risks
Parser path classification changes can shift diagnostics.

## Test/build signals
The `.rast` expectation records the parse tree and error ranges.
