# Research: sources/rust-clippy/clippy_lints/src/default_union_representation.rs

## Purpose
This file implements `DEFAULT_UNION_REPRESENTATION`, a restriction lint that warns when a union with multiple non-zero-sized fields lacks `#[repr(C)]`.

## Important APIs and Data Structures
- `DefaultUnionRepresentation` is a stateless late lint pass.
- `check_item` inspects HIR items for unions.
- `is_union_with_two_non_zst_fields` counts non-ZST fields.
- `is_zst` asks rustc layout computation whether a field type has zero size.
- `has_c_repr_attr` looks for `ReprAttr::ReprC`.

## Control Flow
For each non-expanded item, the pass checks whether it is a union with at least two fields whose instantiated layout is not zero-sized. It then checks for a `repr(C)` attribute. If absent, it emits a warning with help suggesting `#[repr(C)]` on the union.

## Dependencies
The file uses rustc HIR item and attribute structures, repr attributes, type layout computation, ADT fields, generic args, and late lint APIs. It uses Clippy diagnostics for help text.

## Integration Points
This standalone late lint pass depends on rustc layout queries to avoid warning on unions where field offsets do not matter because fewer than two non-ZST fields exist.

## Risks
Layout computation can fail for generic or otherwise unresolved fields; the implementation treats failures as non-ZST false, which may suppress diagnostics. The lint is restriction-level because default `repr(Rust)` unions can be acceptable when layout is not relied on.

## Test and Build Signals
Tests should cover unions with two non-ZST fields, one non-ZST plus ZSTs, all-ZST fields, generic fields, `repr(C)`, macro expansions, and layout failures. Build signals include rustc layout API changes and HIR repr attribute representation changes.
