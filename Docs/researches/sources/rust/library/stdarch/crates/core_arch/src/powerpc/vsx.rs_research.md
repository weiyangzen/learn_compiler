# Research: sources/rust/library/stdarch/crates/core_arch/src/powerpc/vsx.rs

## Purpose
This file implements shared PowerPC VSX intrinsics and VSX vector types that are available to both PowerPC and PowerPC64 architecture modules. It focuses on 128-bit long, double, and mask vectors plus permute and merge helpers.

## Important APIs/Data Structures
- Defines PowerPC-specific vector aliases:
  - `vector_signed_long`
  - `vector_unsigned_long`
  - `vector_bool_long`
  - `vector_double`
- Provides conversions between `m64x2` and `vector_bool_long`.
- Binds LLVM intrinsic `llvm.ppc.altivec.vperm` as `vperm`.
- Sealed traits:
  - `VectorPermDI` abstracts types accepted by `vec_xxpermdi`.
  - `VectorMergeEo` abstracts types accepted by `vec_mergee` and `vec_mergeo`.
- Public APIs:
  - `vec_xxpermdi<T, const DM: i32>`
  - `vec_mergee<T>`
  - `vec_mergeo<T>`

## Control Flow
- `vec_xxpermdi` validates the two-bit immediate with `static_assert_uimm_bits!`, then dispatches through `VectorPermDI`.
- The internal `xxpermdi` converts vectors to `i64x2`, chooses one of four `simd_shuffle!` masks from `dm & 0b11`, and transmutes back.
- `vec_mergee` and `vec_mergeo` dispatch through `VectorMergeEo`, whose implementations call byte-permute masks through `vec_perm`.
- Endianness-sensitive `assert_instr` annotations distinguish extended mnemonics on big- and little-endian targets.

## Dependencies
- Imports all PowerPC public vector aliases with `crate::core_arch::powerpc::*`.
- Uses `crate::core_arch::simd::*` for lane vector types and `simd_shuffle!`.
- Uses `crate::mem::transmute` for ABI-compatible vector reinterpretation.
- Depends on Altivec support for merge helpers and VSX support for `xxpermdi`.
- Test code uses `stdarch_test::simd_test` and architecture-specific `core_arch::arch::powerpc` or `powerpc64` imports.

## Integration Points
- Re-exported by `powerpc/mod.rs` and indirectly by `powerpc64/mod.rs`.
- Provides type and trait machinery used by architecture consumers expecting C-style overloaded PowerPC vector intrinsics.
- Tests exercise the APIs through both `powerpc` and `powerpc64` import paths.

## Risks
- Endianness is central to both semantics and instruction assertions; byte order mistakes can pass on one target and fail on another.
- The sealed-trait overload model relies on precise `transmute` compatibility among vector aliases.
- `vec_xxpermdi` immediate handling must remain compile-time constrained, or backend codegen can become invalid.

## Test/Build Signals
- Public and internal wrappers carry `assert_instr` attributes for VSX or Altivec mnemonics where backend support permits.
- The local `tests` module verifies `vec_xxpermdi` for unsigned, signed, mask, and double vectors across all four `DM` values.
- Merge functions rely more on instruction assertions than explicit value tests in this file.
