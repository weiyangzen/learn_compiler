# Research: sources/rust/compiler/rustc_codegen_ssa/src/debuginfo/mod.rs

## Purpose

`debuginfo/mod.rs` provides shared debug-info helpers for enum representation decisions and discriminant tag typing. It also exposes the `type_names` submodule that computes debuginfo-facing type names.

## Important APIs and Data Structures

- `pub mod type_names` exports the type-name construction utilities used by debuginfo backends.
- `wants_c_like_enum_debuginfo` decides whether an enum should be described as a DWARF C-like enumeration instead of a struct with variant metadata.
- `tag_base_type` returns the Rust type used to describe an enum or coroutine discriminant tag and bugs if no tag exists.
- `tag_base_type_opt` implements the underlying optional extraction from `TyAndLayout`.

## Control Flow

`wants_c_like_enum_debuginfo` first requires an ADT enum. For MSVC/C++-like debuginfo, it rejects 128-bit enum tags because that representation is not used there. It then permits C-like enum debuginfo for non-zero-sized single-fieldless enums and multi-variant fieldless enums, while rejecting empty enums, zero-sized single-variant enums, and enums carrying fields.

`tag_base_type_opt` accepts enum and coroutine layouts. Empty or single-variant layouts have no tag. Multiple-variant niche encodings normalize pointer/float/int niches to unsigned integer tag types, with pointer niches converted to pointer-sized integers for debugger compatibility. Direct encodings preserve the primitive tag's signedness.

## Dependencies

The file depends on `rustc_abi` layout primitives (`Variants`, `TagEncoding`, `Primitive`, `Integer`, `Size`), `rustc_middle::ty` and layout APIs, and `type_names::cpp_like_debuginfo` for target-specific debug format behavior.

## Integration Points

Backends use these helpers while emitting enum and coroutine debug metadata. `type_names.rs` calls `wants_c_like_enum_debuginfo` when deciding whether to wrap MSVC enum names in the fallback representation. The tag typing helpers coordinate with layout computation so debuginfo describes the actual ABI tag shape.

## Risks

Debuggers are sensitive to the chosen enum representation. Using C-like enum debuginfo for the wrong layout can hide payload fields or misrepresent niche encodings. Pointer niche conversion intentionally favors debugger compatibility over preserving pointer type identity. The 128-bit MSVC branch must stay aligned with downstream CodeView/NatVis constraints.

## Test and Build Signals

Signals include debuginfo tests for fieldless enums, empty enums, single-variant enums, niche-optimized enums, coroutine discriminants, and MSVC debug output. Cross-checking DWARF and CodeView consumers is important because the same Rust layout may require different debugger-facing descriptions.
