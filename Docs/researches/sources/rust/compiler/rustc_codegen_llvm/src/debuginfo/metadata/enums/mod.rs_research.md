# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/metadata/enums/mod.rs

## Purpose

This module coordinates enum and coroutine debuginfo generation. It chooses among C-style enum, native DWARF variant-part, and cpp-like debugger encodings, and provides shared helpers for variant struct types, coroutine state struct types, enumeration metadata, and discriminant calculation.

## Important APIs/Data Structures

`build_enum_type_di_node` is the enum entry point. `build_coroutine_di_node` is the coroutine entry point. Both delegate to `cpp_like` or `native` submodules unless the enum qualifies for C-style enum debuginfo.

`build_c_style_enum_di_node` and `build_enumeration_type_di_node` create `DW_TAG_enumeration_type` metadata for fieldless enums and synthetic variant-name enums.

`build_enum_variant_struct_type_di_node` creates the struct type for one enum variant's fields. `build_coroutine_variant_struct_type_di_node` creates a similar struct for one coroutine state, combining state-specific saved locals with common upvars.

`DiscrResult` models no discriminant, exact discriminant, or inclusive valid range. `compute_discriminant_value` computes direct or niche discriminant information from layout.

## Control Flow

Enum construction first obtains layout. If `wants_c_like_enum_debuginfo` is true, the module emits a single enumeration type from variant names and discriminant values. Otherwise it dispatches to cpp-like or native encoding based on `cpp_like_debuginfo`.

Variant struct construction uses the enum's overall size and alignment, attaches the struct under the top-level enum DI node, creates one field metadata node per variant field, and adds generic type parameters. Coroutine state construction similarly walks the coroutine layout's variant fields and prefix upvars.

`compute_discriminant_value` handles single/empty layouts as no discriminant, direct-tag layouts as exact values from `discriminant_for_variant`, and niche layouts as exact values for tagged variants or a valid-range result for the untagged variant.

## Dependencies

The module depends on ABI layout variants, tag encodings, coroutine layout data, type-name and C-like enum policy helpers from `rustc_codegen_ssa`, local metadata field/type helpers, type-map stubs, namespace utilities, and LLVM enumeration APIs.

## Integration Points

`metadata.rs` delegates ADT enum and coroutine type construction here. `native.rs` and `cpp_like.rs` reuse the shared variant struct and discriminant helpers. The resulting DI nodes are cached through the same TypeMap as other type metadata.

## Risks

Enum debuginfo must match Rust layout, including niche encodings and coroutine state layouts. C-style enum detection must stay aligned with debugger expectations. The untagged niche variant has a range rather than a single value, so encoders must not assume every variant has an exact discriminant.

## Test/Build Signals

Signals include correct debugger display for fieldless enums, data-carrying enums, niche-optimized enums, single-variant enums, and async/coroutine state machines under both native and cpp-like debuginfo modes.
