# Research: sources/rustc_codegen_gcc/src/type_.rs

## Purpose

This file implements primitive and derived GCC type construction for the backend. It maps rustc_codegen_ssa type requests to libgccjit scalar, pointer, vector, array, struct, padding, and classification APIs.

## Important APIs and Data Structures

Important APIs include `type_ix`, `type_void`, `type_size_t`, `type_vector`, `type_float_from_ty`, `type_struct`, `type_padding_filler`, `set_struct_body`, `type_named_struct`, and `struct_fields`. Trait implementations cover `BaseTypeCodegenMethods`, `DerivedTypeCodegenMethods`, and `TypeMembershipCodegenMethods`; key data structures are cached `Type` and `Struct` values plus `TyAndLayout` field metadata.

## Control Flow

Control flow is mostly type dispatch. Primitive methods return cached context types, `type_kind` classifies GCC types, `type_array` handles ZST array edge cases on non-`master`, and `struct_fields` walks fields by increasing offset, inserts padding filler, detects packed layout requirements, and appends tail padding.

## Dependencies

It depends on `gccjit`, rustc ABI layout primitives (`Size`, `Align`, `Integer`, `AddressSpace`), rustc type layout data, and the backend's `CodegenCx`, `new_array_type`, and `LayoutGccExt`.

## Integration Points

It integrates with all value lowering that needs backend types, especially `type_of.rs`, places/operands, statics, function declarations, SIMD lowering, and packed/unaligned layout tests.

## Risks

Risks include approximate integer sizing in `type_ix`, ignored address spaces in pointer creation, unimplemented vector length and unsupported type classifications, packed struct support gated on newer libgccjit, and padding mistakes that would break Rust ABI layout.

## Test and Build Signals

Signals include compiling layout-heavy run tests (`structs`, `tuple`, `return-tuple`, `packed_u128`, `slice`), 128-bit integer tests, packed UI failures, and any rustc_codegen_ssa type-kind assertions during backend builds.
