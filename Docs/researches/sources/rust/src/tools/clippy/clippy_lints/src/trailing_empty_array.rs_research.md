# Research: sources/rust/src/tools/clippy/clippy_lints/src/trailing_empty_array.rs

## Purpose
Implements `TRAILING_EMPTY_ARRAY`, warning when a struct ends with a zero-length array and lacks a `repr` attribute.

## Important APIs/Data Structures
`is_struct_with_trailing_zero_sized_array` inspects `ItemKind::Struct`, fetches the last field type, normalizes it, and checks for `ty::Array` with target usize length `0`.

## Control Flow
`check_item` calls the helper, then suppresses items with any `repr` attribute and items inside tests. Matching structs receive a help diagnostic recommending `#[repr(C)]` or another `repr`.

## Dependencies
Uses Clippy `has_repr_attr` and `is_in_test`, rustc type normalization, HIR item/field metadata, and const array length conversion.

## Integration Points
Late item lint. It relies on type information rather than syntax, so type aliases or normalized field types can be handled.

## Risks
Some Rust-only code may use trailing empty arrays intentionally, but the lint assumes layout intent. Any `repr` attribute suppresses, not only `repr(C)`.

## Test/Build Signals
Tests should cover named and tuple structs if represented in HIR fields, trailing vs non-trailing zero arrays, nonzero arrays, `repr(C)`/other reprs, type aliases, const lengths, and test-module suppression.
