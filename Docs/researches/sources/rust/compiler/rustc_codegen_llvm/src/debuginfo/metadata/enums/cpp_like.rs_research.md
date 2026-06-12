# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/metadata/enums/cpp_like.rs

## Purpose

This file emits cpp-like enum and coroutine debuginfo for debugger ecosystems that expect C++-style structures, especially MSVC/NatVis consumers. Instead of native DWARF variant parts, it represents Rust enums as unions with one wrapper field per variant, explicit tag fields, and static members that encode variant names and discriminant values or ranges.

## Important APIs/Data Structures

`build_enum_type_di_node` builds the top-level union for Rust enums. `build_coroutine_di_node` builds the same style for coroutine states.

Key helpers include `build_single_variant_union_fields`, `build_union_fields_for_enum`, `build_variant_names_type_di_node`, `build_variant_struct_wrapper_type_di_node`, `build_union_fields_for_direct_tag_coroutine`, and `build_union_fields_for_direct_tag_enum_or_coroutine`.

Constants such as `NAME`, `DISCR_EXACT`, `DISCR_BEGIN`, `DISCR_END`, and their 128-bit split forms define the contract expected by NatVis visualizers. `TAG_FIELD_NAME`, `tag128_lo`, and `tag128_hi` describe the top-level discriminant field layout. `VariantFieldInfo` carries per-variant metadata.

## Control Flow

Top-level enum construction creates a union stub, then branches on layout. Empty enums emit no members. Single-variant enums emit one variant field plus a static virtual tag value. Direct-tag and niche-tag enums build a `VariantNames` enumeration, one real variant struct per variant, then wrapper structs containing a `value` field and static associated constants for name/discriminant metadata.

The shared union-field helper adds one union member per variant, then adds the actual tag field. If the tag is wider than 64 bits, it emits two `u64` fields at endian-sensitive offsets. Otherwise it emits a single `tag` field using the layout's tag field.

Wrapper struct construction translates `DiscrResult` into exact, range, exact-128, or range-128 metadata. Non-name discriminant associated constants are forced to `u64` metadata for debugger compatibility, and all static members are wrapped in `const` qualified types so LLDB can inspect them.

Coroutine construction requires direct-tag layouts, builds variant names from coroutine variant indices, collects discriminants from coroutine args, creates per-state variant structs, and feeds them through the same union-field helper.

## Dependencies

The file depends on enum/coroutine layout information, endian and size/alignment ABI details, LLVM static member type APIs, DWARF const-type tags, local metadata helpers, shared enum discriminant/variant struct builders, and type-map recursion handling.

## Integration Points

`metadata/enums/mod.rs` dispatches here when `cpp_like_debuginfo` is enabled. The emitted field and static-member names are an integration contract with `intrinsic.natvis` and debugger visualizers.

## Risks

Changing field or associated-constant names can break NatVis decoding. 128-bit discriminants require correct endian splitting and consistent low/high static members. Niche range handling must support wrapping ranges. The representation is intentionally debugger-oriented and does not mirror Rust semantics directly.

## Test/Build Signals

Signals include Visual Studio/WinDbg/NatVis display of Rust enums, correct active variant detection for direct and niche tags, correct single-variant display through the virtual tag, and correct behavior for 128-bit discriminant layouts.
