# Research: sources/rust/compiler/rustc_codegen_gcc/src/common.rs

## Purpose

`common.rs` implements constant construction, scalar lowering, string/byte constants, pointer offsets, and GCC type reflection helpers for the GCC backend. It adapts rustc's `ConstCodegenMethods` to libgccjit values.

## Important APIs/Data Structures

- `CodegenCx::const_ptrcast`, `const_bytes`, `const_u16`, `const_bitcast`, and private `global_string`.
- `bytes_in_context(cx, bytes)` emits byte arrays, optimized into `u64` or `u32` arrays when length alignment permits.
- `type_is_pointer(typ)` checks GCC pointer types.
- `ConstCodegenMethods for CodegenCx` implements null, undef, poison, integer, float, string, struct, vector, scalar, and pointer-offset constants.
- `SignType` maps GCC integer types between signed and unsigned variants.
- `TypeReflection` identifies Rust fixed-width integer types, C integer types, and vector types.

## Control Flow

Byte constants are emitted as array constructors. The function chooses 64-bit chunks when the byte length is divisible by 8, 32-bit chunks when the remainder is 4, and raw `u8` otherwise, using target endianness for integer reconstruction.

String constants are cached by text in `const_str_cache`. A new string becomes a private global initialized with a GCC string literal, and `const_str` returns a pointer cast to Rust `str` data plus the length.

`scalar_to_backend` handles integer and pointer scalars. Integer scalars are converted to a target-width integer and cast or bitcast into the requested type. Pointer scalars inspect provenance, resolve allocations through `tcx.global_alloc`, handle zero-sized memory by synthesizing aligned integer pointers, emit memory/function/vtable/static addresses, apply byte offsets, and cast or dereference depending on whether the destination layout is pointer-like.

Type reflection helpers compare against cached `CodegenCx` types, sometimes using `is_compatible_with`, sometimes `unqualified`, to handle libgccjit qualified or aligned types.

## Dependencies

- `consts::const_alloc_to_gcc` converts Rust allocations to GCC constants.
- `context::new_array_type` builds array types across libgccjit API variants.
- `type_of::LayoutGccExt` maps Rust layouts to GCC types.
- rustc MIR interpreter types provide `Scalar`, `GlobalAlloc`, pointer provenance, and allocation data.
- `rustc_abi` supplies scalar layout, pointer size, alignment, and endianness.

## Integration Points

- Static initialization in `consts.rs` calls into `const_bytes`, `scalar_to_backend`, and struct/vector constant APIs.
- Builder arithmetic and casts rely on `SignType` and `TypeReflection`.
- Vtable/function/static pointer constants integrate with `CodegenCx::get_fn_addr`, `get_static`, and `static_addr_of`.
- The string cache prevents duplicate private globals for identical string constants.

## Risks

- `const_undef` creates a local in the current function, so it requires `current_func` and is not a true global constant representation.
- Poison and undef are treated the same.
- `const_to_opt_uint` and `const_to_opt_u128` are unimplemented and always return `None`.
- `global_string` has a FIXME for non-null-terminated strings.
- `const_bitcast` avoids some vector pointer cases by panicking and notes that bitcasts can make values non-constant.
- Pointer scalar lowering uses casts through `usize` and dereferences for non-pointer primitive layouts, which is sensitive to provenance and GCC constant-expression behavior.
- Undefined bytes in allocations are currently materialized elsewhere as arbitrary inspected bytes.

## Test/Build Signals

- Constant tests should cover strings, byte arrays of lengths divisible by 8, with remainder 4, and arbitrary lengths on little- and big-endian targets.
- Static/vtable/function pointer constants should exercise provenance and byte offsets.
- ZST allocation constants should verify aligned synthesized pointers.
- Integer constants should cover bool, signed, unsigned, 128-bit native and non-native representations.
- Type reflection paths are implicitly tested by arithmetic, casts, atomics, and vector operations.
