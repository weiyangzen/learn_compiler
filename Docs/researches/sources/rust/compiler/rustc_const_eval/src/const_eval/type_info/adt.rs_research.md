# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/type_info/adt.rs

## Purpose
This file implements ADT-specific type-info serialization for structs, unions, enums, variants, fields, and generic arguments. It is the ADT branch of the `type_info.rs` writer.

## Important APIs/Data Structures
- `write_adt_type_info` chooses `Struct`, `Union`, or `Enum` type-info variants.
- `write_struct_type_info`, `write_union_type_info`, and `write_enum_type_info` fill ADT metadata.
- `write_enum_variant` serializes one enum variant.
- `write_variant_fields` writes field metadata slices.
- `write_generics` and `write_generic_lifetime`/`write_generic_type`/`write_generic_const` encode generic arguments.

## Control Flow
The entry point downcasts the destination `TypeKind` payload based on `AdtKind`, projects the payload field, delegates to the specific writer, and returns the selected variant index. Struct and union writers compute layout, then write generics, fields, and non-exhaustive status. Enum writing computes the enum layout, allocates a slice for all variants, and writes each variant with its name, fields, and non-exhaustive flag. Generic arguments are emitted as a slice whose elements are downcast by argument kind.

## Dependencies
The file depends on rustc ADT definitions, variants, generic args, const values, layouts, `FieldIdx`/`VariantIdx`, symbol names in type-info ADTs, and helper methods from `type_info.rs` such as `write_field`, `allocate_fill_and_write_slice_ptr`, and `write_type_id`.

## Integration Points
`type_info.rs` calls `write_adt_type_info` for `ty::Adt`. `machine.rs` exposes this via the `type_of` intrinsic. Field metadata integrates with layout offset computation and `VariantDef` field names.

## Risks
Generic const handling requires `ConstKind::Value` and bugs for unevaluated/generic consts. The format has a FIXME noting no semver considerations, so core type-info layout changes can break it. Field offsets and variant layouts must match codegen-visible layout, especially for enums and unions.

## Test/Build Signals
Signals include type-info tests for structs, tuple structs, unions, enums with variants, non-exhaustive attributes, generic type/lifetime/const parameters, and field offsets. Build failures will occur if `VariantDef`, `GenericArgs`, or type-info symbol names change.
