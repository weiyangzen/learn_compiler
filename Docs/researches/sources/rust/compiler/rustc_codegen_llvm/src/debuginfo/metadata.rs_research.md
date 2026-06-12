# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/metadata.rs

## Purpose

This file builds LLVM debug metadata for Rust types, source files, compile units, globals, vtables, and related type members. It is the main dispatcher from `rustc_middle::ty::Ty` to LLVM `DIType` nodes and contains target/debugger-specific type encodings.

## Important APIs/Data Structures

`type_di_node` and `spanned_type_di_node` are the main type metadata entry points. They use `UniqueTypeId` and `TypeMap` to reuse type nodes and dispatch by `TyKind`.

Important builders include `build_fixed_size_array_di_node`, `build_pointer_or_reference_di_node`, `build_subroutine_type_di_node`, `build_dyn_type_di_node`, `build_slice_type_di_node`, `build_basic_type_di_node`, `build_struct_type_di_node`, `build_union_type_di_node`, `build_tuple_type_di_node`, `build_closure_env_di_node`, `build_vtable_type_di_node`, and `build_unsafe_binder_type_di_node`.

File and unit APIs include `file_metadata`, `unknown_file_metadata`, `create_file`, `build_compile_unit_di_node`, and `file_metadata_from_def_id`.

Global/vtable APIs include `build_global_var_di_node`, `apply_vcall_visibility_metadata`, `create_vtable_di_node`, and `extend_scope_to_file`.

## Control Flow

Type construction starts in `spanned_type_di_node`: compute a unique ID, return a cached DI node if present, match the Rust type kind, build the appropriate metadata, then insert or validate the TypeMap entry. Primitive types become basic types, arrays become DI arrays, slices and `str` currently use element type metadata, wide pointers become two-field structs, ADTs dispatch to struct/union/enum builders, closures/coroutine closures become environment structs, and coroutine/enums delegate to `metadata/enums`.

Aggregate builders generally create a stub with `type_map::stub`, then fill fields and generic parameter arrays through `build_type_with_children`. Struct and union field builders use layout offsets, visibility flags, and optional definition-line metadata. Tuple and closure builders synthesize field names. Scalable vector debuginfo builds an LLVM vector type with an AArch64 VG-register expression for dynamic length.

File metadata is cached by stable source-file ID and hash. It respects path remapping, optionally embeds source text, and records supported source checksums. Compile unit metadata uses a unique codegen-unit-suffixed name, producer string, split DWARF path, debug emission kind, and debug-name-table policy.

Global variable metadata is emitted only with full debuginfo and non-nested statics. Vtable metadata describes common and trait-specific vtable entries and can attach LLVM type/vcall visibility metadata for virtual function elimination under fat LTO.

## Dependencies

The file depends on rustc type/layout/session APIs, source maps and path remapping, `rustc_codegen_ssa` type-name helpers, symbol mangling, trait-ref type IDs, LLVM DIBuilder FFI, local enum metadata, type-map recursion handling, namespace utilities, DWARF constants, and debug context helpers.

## Integration Points

`debuginfo/mod.rs` calls this module for function signatures, variable types, globals, vtables, source files, compile units, and lexical-block file extensions. Enum-specific work is delegated to `metadata/enums`. Type recursion and caching are delegated to `metadata/type_map`.

## Risks

The mapping from Rust layouts to debugger-visible types is intentionally approximate in places, such as slices as element types, `dyn` as an empty struct, `Box` as a pointer when allocator layout permits, and MSVC-specific primitive names. Layout or ABI changes can require matching debuginfo updates. Recursive type handling, source remapping, and vtable metadata must remain consistent with LLVM verifier and debugger expectations.

## Test/Build Signals

Signals include valid LLVM IR with debuginfo, correct debugger display for primitives, structs, unions, tuples, closures, slices, trait objects, vtables, scalable vectors, and statics. Split DWARF builds should have unique compile-unit names, and path-remapped builds should show sensible file paths and checksums.
