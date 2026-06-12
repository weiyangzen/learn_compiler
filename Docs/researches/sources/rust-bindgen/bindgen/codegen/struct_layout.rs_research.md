# Research: sources/rust-bindgen/bindgen/codegen/struct_layout.rs

## Purpose

This module tracks compound layout during Rust struct/union code generation. It computes when explicit padding fields, tail padding, dummy alignment fields, and flexible-array handling are needed so emitted Rust layouts match C/C++ layouts as closely as possible.

## Important APIs and Data Structures

- `const MAX_GUARANTEED_ALIGN: usize = 8` is the maximum alignment assumed to be safely representable without special handling.
- `pub(crate) struct StructLayoutTracker<'a>` stores the current compound name, context, `CompInfo`, packing/union state, known layout, latest offset, padding counter, latest field layout, max field alignment, bitfield/flexible-array markers, and field visibility.
- `pub(crate) fn align_to(size, align)` rounds a size up to an alignment.
- Public tracker methods include `new`, `can_copy_union_fields`, `is_rust_union`, `saw_flexible_array`, `saw_vtable`, `saw_base`, `saw_bitfield_unit`, `saw_field`, `saw_field_with_layout`, `add_tail_padding`, `pad_struct`, and `requires_explicit_align`.
- Private helpers `padding_bytes`, `padding_field`, and `align_to_latest_field` implement offset and padding mechanics.

## Control Flow

`CompInfo::codegen` creates a tracker before emitting compound fields. As codegen sees vtable pointers, base classes, bitfield units, and fields, it calls the corresponding `saw_*` method. The tracker updates offsets, max alignment, and flags, and may return a padding field token to insert before or after real fields.

`saw_field` obtains the field layout from the IR type, corrects array-of-overaligned-struct sizing in a targeted workaround, and delegates to `saw_field_with_layout`. `saw_field_with_layout` aligns against previous fields, computes padding from explicit bit offsets or normal layout rules, suppresses padding for packed types/unions, emits padding only when it is useful or forced, updates offsets, and returns a generated padding token when needed.

`pad_struct` compares the final observed offset with the compound layout and may emit final padding to reach the expected size. `add_tail_padding` emits explicit tail padding only when `force_explicit_padding` is enabled. `requires_explicit_align` tells the caller whether `repr(align)` or an alignment field is needed.

## Dependencies

The module depends on parent `helpers` and `access_specifier`, IR `CompInfo`, `BindgenContext`, `Layout`, `Type`, `TypeKind`, `FieldVisibilityKind`, `proc_macro2`, `quote`, and `std::cmp`.

## Integration Points

`codegen/mod.rs` uses this tracker throughout `CompInfo`, `FieldData`, and `BitfieldUnit` emission. The tracker is also tied to options such as `force_explicit_padding`, packed compound detection, Rust union generation, and flexible-array DST support.

## Risks

- Layout state is sequential and sensitive to call order; missing a `saw_*` call can silently produce incorrect generated layout.
- Packed structs, bitfields, unions, over-aligned arrays, and flexible array members have special cases that can interact in subtle ways.
- `add_tail_padding` in this source shows a duplicated `comp_name` parameter in the signature, which would be a compile-time issue unless this file is intentionally captured from a modified or intermediate state.
- The code logs and returns `None` when calculated layout exceeds known layout in `pad_struct`, which avoids panics but may let incorrect layout continue without generated padding.
- `requires_explicit_align` forces alignment for high-alignment fields to work around compiler behavior, which may generate redundant attributes.

## Test/Build Signals

The file includes `test_align_to`, covering basic alignment rounding. Broader signals come from generated layout tests in `codegen/mod.rs`, Rust compilation of emitted padding/alignment fields, and debug/warn logs about wrong layout calculations or unknown attributes.
