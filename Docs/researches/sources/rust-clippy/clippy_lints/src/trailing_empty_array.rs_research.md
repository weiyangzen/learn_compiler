# Research: sources/rust-clippy/clippy_lints/src/trailing_empty_array.rs

## Purpose
Implements the `TRAILING_EMPTY_ARRAY` nursery lint. It warns when a struct ends with a zero-length array field but has no `repr` attribute, a pattern usually used for FFI or manual layout assumptions.

## Important APIs/Data Structures
`TrailingEmptyArray` is a late lint. `is_struct_with_trailing_zero_sized_array` checks `ItemKind::Struct`, the last field's normalized type, and array length.

## Control Flow
`check_item` calls the helper, then suppresses items with any `repr` attribute or in tests. Matching structs receive a help diagnostic suggesting `#[repr(C)]` or another layout attribute.

## Dependencies
The lint depends on HIR item/struct data, type normalization through `tcx.normalize_erasing_regions`, array-length evaluation to target `usize`, Clippy `has_repr_attr`, and test-context detection.

## Integration Points
It integrates with rustc layout/type information rather than only syntax, so type aliases and normalized forms can be handled by type inspection.

## Risks
Zero-length trailing arrays may be intentional in Rust-only code, though the lint assumes layout control is likely needed. It does not choose a specific repr beyond recommending one.

## Test/Build Signals
No inline tests are present. UI tests should cover repr and no-repr structs, non-trailing zero arrays, nonzero arrays, test-context suppression, type aliases/normalization, and tuple/unit structs.
