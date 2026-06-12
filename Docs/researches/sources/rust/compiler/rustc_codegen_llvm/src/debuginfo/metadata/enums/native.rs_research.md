# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/metadata/enums/native.rs

## Purpose

This file emits native DWARF-style debuginfo for Rust enums and coroutines. The representation is a top-level `DW_TAG_structure_type` containing a `DW_TAG_variant_part`, a discriminant member when present, and `DW_TAG_variant` entries that refer to per-variant struct types.

## Important APIs/Data Structures

`build_enum_type_di_node` builds the top-level enum structure. `build_coroutine_di_node` builds a coroutine environment with the same variant-part shape. `build_enum_variant_part_di_node` creates the synthetic variant-part type. `build_discr_member_di_node` creates the tag member. `build_enum_variant_member_di_node` creates each `DW_TAG_variant`.

`VariantMemberInfo` carries the variant index, display name, per-variant struct type DI node, and optional source location.

## Control Flow

Enum construction validates that the input is a non-C-like enum, computes containing scope, layout, name, visibility, and optional definition location, then creates a struct stub. Its children consist of one variant part. While building that variant part, the code first builds a struct type for every enum variant using the shared helper from `enums/mod.rs`, then builds the variant-part node and fills it with variant member nodes.

Coroutine construction mirrors enum construction. It requires a direct-tag multiple-variant layout, obtains coroutine layout and common upvar names, creates per-state variant structs, and emits one variant part for all states.

The discriminant member is omitted for empty or single-variant layouts. For multiple variants it uses the layout's tag field offset, the tag base type, artificial flags, and an empty name except coroutines use `__state`.

Each variant member computes an optional exact discriminant. Untagged niche variants and no-discriminant variants omit `DW_AT_discr_value`. The member points at the already-built variant struct type and uses source location information when available.

## Dependencies

The file depends on ABI variant layout, tag-base type calculation, coroutine layout queries, LLVM DIBuilder variant APIs, local metadata helpers, `type_map::build_type_with_children`, namespace lookup, and shared enum helpers.

## Integration Points

`metadata/enums/mod.rs` dispatches here when cpp-like debuginfo is disabled. The generated nodes are inserted into the common TypeMap and referenced by normal type metadata requests from `metadata.rs`.

## Risks

LLVM's API requires the discriminant member to be created before the variant part, causing an initially misleading containing scope in LLVM IR that is expected to be corrected in generated DWARF. Direct-tag assumptions for coroutines are enforced with internal errors. Niche variants must omit exact discriminants when represented by a range.

## Test/Build Signals

Native DWARF debugger tests should show enum variants and fields accurately, including coroutines with `__state`. LLVM IR verification and DWARF inspection should show variant parts, variant members, and correct tag offsets.
