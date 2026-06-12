# Research: sources/rustc_codegen_gcc/src/type_of.rs

## Purpose

This file converts rustc `TyAndLayout` and function ABI descriptions into GCC backend types. It is the layout-aware layer that decides when Rust values are immediates, scalar pairs, memory aggregates, SIMD vectors, arrays, or function pointers.

## Important APIs and Data Structures

The main API is the `LayoutGccExt` trait with `gcc_type`, `immediate_gcc_type`, `scalar_gcc_type_at`, `scalar_pair_element_gcc_type`, and `pointee_info_at`. It also implements `LayoutTypeCodegenMethods` and uses `uncached_gcc_type`, `CastTarget::gcc_type`, `FnAbiGcc`, `FnAbiGccExt`, `GccType`, and rustc layout enums such as `BackendRepr`, `FieldsShape`, and `Variants`.

## Control Flow

Control flow first handles scalar, SIMD, scalar-pair, and memory representations. Non-scalar types are cached by type and variant, regions are erased to avoid duplicate types, named structs may be deferred until fields can be set, and scalar/pair helpers choose integer, float, pointer, or bool immediate representations.

## Dependencies

It depends on rustc ABI/type layout APIs, the backend's ABI conversion module, struct field construction in `type_.rs`, GCC type constructors, and rustc query methods like `layout_of`, `fn_abi_of_fn_ptr`, and pointee info calculation.

## Integration Points

It integrates with function declarations, MIR operand/place lowering, casts, aggregate storage, unsized pointee handling, scalar pair ABI paths, SIMD vector typing, and test cases that exercise packed structs, tuples, slices, function pointers, and extern ABI values.

## Risks

Risks include incorrect caching for variants or erased regions, GCC's lack of pointer vector support requiring pointer-to-usize substitution, incomplete scalable vector and register backend handling, and subtle bool memory-vs-immediate representation mismatches.

## Test and Build Signals

Signals include successful compile/run layout tests, ABI-sensitive tests such as `fn_ptr_transmute_ignored_arg.rs`, `simd-ffi.rs`, `return-tuple.rs`, packed UI failures, and any backend type assertion failures during rustc UI test runs.
