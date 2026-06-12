# Research: sources/rust/compiler/rustc_codegen_llvm/src/type_.rs

## Purpose

`type_.rs` implements LLVM type construction and type-query methods for the backend. It bridges `rustc_codegen_ssa` type traits to LLVM opaque-pointer types, scalar/vector/function/struct creation, layout-derived backend types, and type metadata attachment.

## Important APIs and Data Structures

- `PartialEq`, `Eq`, `Hash`, and `Debug` for `llvm::Type` use pointer identity and LLVM string rendering.
- `GenericCx` methods create named structs, set struct bodies, build integer/vector/scalable-vector/function types, query function params, and inspect struct elements.
- `CodegenCx` helpers map Rust int/uint/float kinds to LLVM types and build padding filler arrays.
- `BaseTypeCodegenMethods`, `LayoutTypeCodegenMethods`, and `TypeMembershipCodegenMethods` are implemented for LLVM codegen contexts.
- `llvm_type_ptr` and `llvm_type_ptr_in_address_space` create opaque LLVM pointer types.

## Control Flow

Most methods directly call LLVM type APIs through the local facade. Query methods allocate a `Vec` with sufficient capacity, ask LLVM to fill raw pointers, and then set the vector length. Type-kind-dependent methods dispatch on `TypeKind`, rejecting pointer element queries because opaque pointers do not expose pointee types. Metadata methods build metadata nodes from constants and attach or replace `MD_type` and `MD_kcfi_type`.

## Dependencies

The file depends on `rustc_abi` scalar/register/layout primitives, `rustc_codegen_ssa` common traits, `rustc_middle` layouts and type kinds, `rustc_target::callconv`, `SmallCStr`, local ABI extensions, `CodegenCx`/`GenericCx`/`SCx`, LLVM FFI, and `type_of::LayoutLlvmExt`.

## Integration Points

This is the backend's implementation of the codegen-SSA type abstraction. Builders, ABI lowering, constants, allocations, loads/stores, function declarations, casts, and type metadata all use these methods to obtain LLVM types consistent with rustc layouts.

## Risks

Opaque pointer semantics mean code must not rely on LLVM pointer element types. Vector and scalable-vector counts are cast to `c_uint`, so callers must provide values LLVM can represent. Raw vector filling relies on LLVM writing exactly the count returned. Padding filler must exactly match layout size and alignment or memory representations become wrong.

## Test and Build Signals

Signals include layout/codegen tests for structs, arrays, vectors, scalable vectors, opaque pointers, bool immediates, KCFI/type metadata, and debug output. LLVM verifier failures or misaligned loads/stores are strong indicators of type lowering defects.
