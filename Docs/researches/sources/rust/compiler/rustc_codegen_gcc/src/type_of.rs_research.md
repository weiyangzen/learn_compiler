# Research: sources/rust/compiler/rustc_codegen_gcc/src/type_of.rs

## Purpose

`type_of.rs` maps rustc `TyAndLayout` values and ABI register descriptions into concrete libgccjit backend types. It is the higher-level layout-to-type layer above the primitive constructors in `type_.rs`.

## Important APIs/Data Structures

Important APIs are `LayoutGccExt` methods (`gcc_type`, `immediate_gcc_type`, `scalar_gcc_type_at`, `scalar_pair_element_gcc_type`, `pointee_info_at`) and the `LayoutTypeCodegenMethods` implementation for `CodegenCx`. `uncached_gcc_type` handles non-scalar layouts, while `type_int_from_ty` and `type_uint_from_ty` are feature-gated helpers for Rust integer types.

## Control Flow

The flow first distinguishes scalar, SIMD vector, scalar-pair, and memory backend representations. Scalar layouts use a separate cache, function pointers route through ABI-aware function pointer type creation, and aggregate layouts use erased regions plus a `(Ty, variant)` cache to avoid recursive duplication. Deferred struct bodies are used for recursive or aggregate types, and scalar pair elements are selected by offset and ABI metadata.

## Dependencies

Dependencies include `gccjit::Type`/`Struct`, rustc ABI layout enums (`BackendRepr`, `FieldsShape`, `Variants`, `PointeeInfo`, `Reg`, `CastTarget`, `FnAbi`), rustc type and layout APIs, and local `abi` and `type_` helpers.

## Integration Points

This file integrates all typed codegen paths: places use `gcc_type`, immediates use `immediate_gcc_type`, ABI code asks for cast and register backend types, and predefinition uses layout lowering for static and function declarations.

## Risks

Risks include cache key mistakes for variants or erased regions, missing support for scalable vectors, mismatched scalar pair offsets, incorrect handling of unsized pointees, and function pointer ABI mismatches. The file must preserve `repr(transparent)` compatibility by relying on layout rather than nominal type identity.

## Test/Build Signals

Signals include successful codegen of enums, scalar pairs, DST pointers, SIMD vectors, function pointers, packed structs, and ABI cast paths. Failures often show up as wrong struct field offsets, bad function signatures, or unsupported layout panics.
