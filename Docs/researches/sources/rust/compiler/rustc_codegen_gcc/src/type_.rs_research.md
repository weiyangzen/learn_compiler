# Research: sources/rust/compiler/rustc_codegen_gcc/src/type_.rs

## Purpose

`type_.rs` implements the GCC backend's low-level type construction and type classification methods required by rustc_codegen_ssa. It maps primitive Rust/backend types to libgccjit types, builds arrays, vectors, structs, function pointers, padding fillers, and exposes type-kind reflection.

## Important APIs/Data Structures

Important APIs are inherent `CodegenCx` helpers such as `type_ix`, `type_void`, `type_size_t`, `type_u*`, `type_ptr_to`, `type_vector`, `type_float_from_ty`, `type_struct`, `type_padding_filler`, `set_struct_body`, and `type_named_struct`. Trait impls cover `BaseTypeCodegenMethods`, `DerivedTypeCodegenMethods`, and `TypeMembershipCodegenMethods`. `struct_fields` converts Rust layouts into GCC field types with padding.

## Control Flow

Primitive queries return cached GCC types from `CodegenCx`. Struct construction creates anonymous or named libgccjit structs, optionally packed, and fills fields by enumerating type slices. `type_kind`, `element_type`, `float_width`, `int_width`, and `val_ty` reflect libgccjit types back into rustc_codegen_ssa categories. Array construction contains a ZST workaround for non-master libgccjit size limits.

## Dependencies

Dependencies include `gccjit::Type`, `Struct`, and `RValue`, rustc ABI sizes/alignments/integers, rustc_codegen_ssa type traits and `TypeKind`, rustc layout metadata, local `TypeReflection`, `new_array_type`, and `LayoutGccExt`.

## Integration Points

This file is a shared foundation for all GCC IR generation. Builder code, ABI lowering, aggregate layout, intrinsic lowering, and static/function declaration code all call these methods to agree on the libgccjit representation of Rust values.

## Risks

Risks include incorrect integer widening in `type_ix`, unimplemented vector length, unsupported float widths, address-space erasure in pointer helpers, and struct padding mistakes. Type identity and compatibility in libgccjit can also diverge from rustc layout expectations.

## Test/Build Signals

Signals include backend compilation, aggregate layout tests, SIMD/vector tests, pointer/address-space tests, and run tests involving arrays, structs, packed fields, and integer/float operations. Libgccjit verifier or compile-time panics often reveal unsupported type-kind cases.
