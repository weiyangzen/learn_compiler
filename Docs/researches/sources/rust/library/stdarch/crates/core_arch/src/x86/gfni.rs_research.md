# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/gfni.rs

## Purpose

This file exposes Rust x86/x86_64 wrappers for Intel Galois Field New Instructions (GFNI). It covers packed byte multiplication over GF(2^8), affine transforms, and inverse-affine transforms for 128-bit, 256-bit, and 512-bit SIMD vectors, including AVX-512 mask and mask-zero variants.

## Important APIs/Data Structures

The public API is the `_mm*_gf2p8*` family: `_mm_gf2p8mul_epi8`, `_mm256_gf2p8mul_epi8`, `_mm512_gf2p8mul_epi8`, `_mm*_gf2p8affine_epi64_epi8`, and `_mm*_gf2p8affineinv_epi64_epi8`, plus `_mask` and `_maskz` forms for `__mmask16`, `__mmask32`, and `__mmask64`. The wrappers operate on `__m128i`, `__m256i`, and `__m512i`, converting them to internal SIMD vectors such as `i8x16`, `i8x32`, and `i8x64`.

The low-level data path is through LLVM intrinsics declared as `vgf2p8mulb_{128,256,512}`, `vgf2p8affineqb_{128,256,512}`, and `vgf2p8affineinvqb_{128,256,512}`. Masked forms use `simd_select_bitmask` to merge computed results with either a source vector or an all-zero vector.

## Control Flow

Each wrapper is a thin, straight-line adapter: validate const immediates where present, reinterpret vector arguments with `as_i8x*`, call the matching LLVM intrinsic, and `transmute` the result back to the public Intel-style vector type. For affine operations, const generic `B` is checked with `static_assert_uimm_bits!(B, 8)` and passed as an `u8` immediate.

The mask variants compute the full intrinsic result first, then select per byte from result/source or result/zero. There is no branching beyond compile-time attributes and test-only code.

## Dependencies

The file depends on shared x86 vector types and masks from `crate::core_arch::x86`, SIMD vector types from `crate::core_arch::simd`, `crate::intrinsics::simd::simd_select_bitmask`, and `crate::mem::transmute`. It also depends on helper macros such as `static_assert_uimm_bits!` from the surrounding `stdarch` infrastructure. Test builds use `stdarch_test::assert_instr` and `simd_test`.

## Integration Points

`x86/mod.rs` reexports this module under the stable `stdarch_x86_avx512` surface. Consumers reach these APIs through `std::arch::x86` or `std::arch::x86_64` when compiled with appropriate target features or guarded by runtime feature detection. The target features differ by width and masking: base 128-bit functions need `gfni`, 256-bit unmasked functions need `gfni,avx`, 512-bit unmasked functions use `gfni,avx512f`, and AVX-512 masked forms add `avx512bw`/`avx512vl` as required by LLVM/codegen.

## Risks

The main risk is feature-gate mismatch between Intel's architectural requirements and LLVM's builtin requirements, especially around AVX-512BW/F/VL combinations. Immediate validation is also critical because affine instructions require an 8-bit constant. Masked behavior is implemented in Rust with `simd_select_bitmask`, so lane width and mask type alignment must remain exact. The extensive use of `transmute` is appropriate for this intrinsics layer but depends on the representations declared in `mod.rs`.

## Test/Build Signals

The test module includes reference implementations for GF(2^8) byte multiplication and affine matrix-vector multiplication, AES S-box data for inverse-affine validation, and coverage for unmasked, mask, and mask-zero variants across 128/256/512-bit widths. Tests are gated with `#[simd_test(enable = "...")]` using combinations such as `gfni`, `gfni,avx`, `gfni,avx512f`, and `gfni,avx512bw,avx512vl`. Instruction selection is checked with `assert_instr` attributes.
