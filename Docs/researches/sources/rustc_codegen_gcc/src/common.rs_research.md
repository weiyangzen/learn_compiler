# Research: sources/rustc_codegen_gcc/src/common.rs

## Purpose

`common.rs` implements constants, scalar conversion, byte-array construction, pointer checks, and GCC type reflection/sign-conversion helpers for `CodegenCx`.

## Important APIs/Data Structures

- `bytes_in_context()` builds GCC array constructors for byte slices, using `u64` or `u32` chunks when possible to reduce rvalue count.
- `type_is_pointer()` detects pointer types through `Type::get_pointee()`.
- `ConstCodegenMethods` implementation provides integer, float, string, struct, vector, null, poison, undef, pointer-offset, and scalar-to-backend conversion.
- `SignType` maps GCC integer types between signed and unsigned forms.
- `TypeReflection` recognizes Rust fixed-width integer types, C integer types, and vector types.

## Control Flow

Constant construction routes simple scalars to libgccjit integer/float constructors. String constants are cached as private globals and returned as fat-pointer components. `scalar_to_backend()` lowers interpreter scalars: integers become typed constants and may be cast or bitcast; pointers inspect global allocation provenance, handle zero-sized allocations with aligned integer pointers, and route memory, functions, vtables, type IDs, and statics to the appropriate static/global/function address path before applying byte offsets.

## Dependencies

The file depends on rustc ABI layouts and interpreter scalars, `GlobalAlloc`, `LayoutOf`, `ConstCodegenMethods`, `StaticCodegenMethods`, `BaseTypeCodegenMethods`, `consts::const_alloc_to_gcc()`, `context::new_array_type()`, and `type_of::LayoutGccExt`.

## Integration Points

`consts.rs` uses these constant APIs when creating static initializers. `builder.rs` uses type-reflection and sign helpers for casts, arithmetic, comparisons, vector handling, and memory operations. Function pointer lowering integrates with `context.rs` and `callee.rs`; static pointer lowering integrates with `consts.rs`.

## Risks

`const_undef()` creates a local variable and requires a current function, which is not a true constant. `const_to_opt_uint()` and `const_to_opt_u128()` are unimplemented placeholders. Byte-array chunking must preserve target endianness. Pointer lowering depends on provenance inspection and casts through `usize`; non-pointer scalar bitcasts can become non-constant in GCC, and several comments call out libgccjit limitations.

## Test/Build Signals

Signals include const strings, large byte allocations, endian-sensitive statics, pointer relocations in constants, zero-sized allocations, vtables, function pointer constants, type IDs, static addresses, bool/scalar-pair loads, and targets with or without native 128-bit integer support.
