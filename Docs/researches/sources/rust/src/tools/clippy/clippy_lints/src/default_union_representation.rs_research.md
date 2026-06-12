# Research: sources/rust/src/tools/clippy/clippy_lints/src/default_union_representation.rs

## Purpose
This module implements `DEFAULT_UNION_REPRESENTATION`, a restriction lint that warns on unions with the default Rust representation when at least two non-zero-sized fields make layout assumptions unsafe.

## Important APIs/Data Structures
The pass is `DefaultUnionRepresentation`. Helpers include `is_union_with_two_non_zst_fields`, `is_zst`, and `has_c_repr_attr`.

## Control Flow
`check_item` skips macro expansions, checks whether an item is a union with at least two non-ZST fields, verifies it lacks `#[repr(C)]`, and emits a help message suggesting an explicit C representation. Field sizes are determined through `cx.layout_of`; layout failures are treated as non-ZST for conservative linting.

## Dependencies
The code depends on HIR item classification, rustc type/layout queries, `ReprAttr` parsing via `find_attr!`, and Clippy diagnostics.

## Integration Points
This late pass plugs into Clippy's restriction lint set and relies on rustc layout information to avoid warning on unions where all but one field are ZSTs.

## Risks
Layout queries can fail for some generic or unevaluated field types, which may produce conservative warnings. The lint only treats `repr(C)` as satisfying the requirement; other representations may still be intentionally omitted or handled elsewhere.

## Test/Build Signals
Tests should cover one-field unions, multiple ZST fields, multiple non-ZST fields, `#[repr(C)]`, macro-generated unions, and generic unions where layout information may be incomplete.
