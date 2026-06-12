# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512ifma.rs

## Purpose

This file exposes Rust `core_arch::x86` wrappers for Intel AVX-512 IFMA52 and AVX IFMA packed unsigned 52-bit integer multiply-add intrinsics. The operations multiply the low 52 bits of each `b` and `c` 64-bit lane, produce a 104-bit intermediate value, add either the high or low 52-bit portion to the corresponding accumulator lane in `a`, and return the vector result.

The module covers 512-bit, 256-bit, and 128-bit vector widths. The 512-bit forms require `avx512ifma`; the 256-bit and 128-bit AVX-512 forms require `avx512ifma,avx512vl`; separate `_avx_` 256-bit and 128-bit forms require `avxifma`.

## Important APIs and Data Structures

- Vector types: `__m512i`, `__m256i`, and `__m128i`.
- Mask type: `__mmask8`, used for all widths because the operation is lane-wise over 64-bit elements.
- Public high-half APIs: `_mm512_madd52hi_epu64`, `_mm256_madd52hi_avx_epu64`, `_mm256_madd52hi_epu64`, `_mm_madd52hi_avx_epu64`, and `_mm_madd52hi_epu64`, plus masked and zero-masked AVX-512 variants.
- Public low-half APIs: `_mm512_madd52lo_epu64`, `_mm256_madd52lo_avx_epu64`, `_mm256_madd52lo_epu64`, `_mm_madd52lo_avx_epu64`, and `_mm_madd52lo_epu64`, plus masked and zero-masked AVX-512 variants.
- LLVM intrinsic bindings:
  - `llvm.x86.avx512.vpmadd52l.uq.128`
  - `llvm.x86.avx512.vpmadd52h.uq.128`
  - `llvm.x86.avx512.vpmadd52l.uq.256`
  - `llvm.x86.avx512.vpmadd52h.uq.256`
  - `llvm.x86.avx512.vpmadd52l.uq.512`
  - `llvm.x86.avx512.vpmadd52h.uq.512`

All public functions are `#[inline]`, stabilized under `stdarch_x86_avx512` since Rust 1.89, and annotated with `#[target_feature]` to encode the required CPU features. Test-only `assert_instr` attributes check for `vpmadd52huq` or `vpmadd52luq` code generation.

## Control Flow

The unmasked functions are direct wrappers around the corresponding unsafe LLVM intrinsic declaration. For example, the 512-bit high-half function calls `vpmadd52huq_512(a, b, c)`, while the low-half form calls `vpmadd52luq_512(a, b, c)`.

The masked functions compute the full intrinsic result first, then merge it with a passthrough vector using `simd_select_bitmask`. The regular mask forms use `a` as the fallback value, matching the documented merge semantics. The zero-mask forms use the appropriate zero vector constructor, such as `_mm512_setzero_si512`, `_mm256_setzero_si256`, or `_mm_setzero_si128`, as the fallback value.

There is no complex branching inside the wrappers. The effective control flow is determined by compile-time target-feature gating and by mask-bit selection in `simd_select_bitmask`.

## Dependencies

- Imports all local x86 vector and helper definitions through `crate::core_arch::x86::*`.
- Imports `crate::intrinsics::simd::simd_select_bitmask` for mask merge and zero-mask behavior.
- Depends on LLVM x86 AVX-512 IFMA intrinsic symbols through `unsafe extern "C"` declarations with `#[link_name]`.
- Test code depends on `stdarch_test::simd_test`, `stdarch_test::assert_instr`, constructors such as `_mm512_set1_epi64`, `_mm256_set1_epi64x`, and equality helpers such as `assert_eq_m512i`, `assert_eq_m256i`, and `assert_eq_m128i`.

## Integration Points

This file is part of the x86 `core_arch` intrinsic surface and is expected to be re-exported through the surrounding architecture modules. Callers integrate with it by compiling functions with the matching target feature or by using runtime feature detection before calling these target-feature functions.

The LLVM bindings are the critical backend integration point: each Rust wrapper relies on LLVM lowering the named intrinsic to the expected IFMA instruction. The `assert_instr` annotations connect the API surface to the test harness by verifying generated instruction mnemonics under test builds.

The mask wrappers integrate with the generic SIMD selection intrinsic rather than binding to separate masked LLVM intrinsics. This keeps the public semantics expressed in Rust while relying on codegen to form efficient masked instructions.

## Risks

- The masked documentation says elements are copied from `k` when a mask bit is not set, but the implementation copies from `a`; this appears to be wording drift in comments, because merge-mask intrinsic semantics use the passthrough vector, not the mask value.
- All wrappers rely on unsafe LLVM intrinsic declarations. A wrong `link_name`, vector width, or high-versus-low binding would silently give the wrong operation while preserving the Rust type signature.
- The `_avx_` variants use `#[target_feature(enable = "avxifma")]`, while the non-`_avx_` 128-bit and 256-bit variants require `avx512ifma,avx512vl`. Maintaining this distinction is important for correct availability and dispatch.
- The mask type is always `__mmask8`; only the low number of mask bits is meaningful for 128-bit and 256-bit vectors. Tests should continue to exercise merge and zero behavior across widths.
- The functions expose target-feature-specific code. Calling them without satisfying CPU feature preconditions is unsafe at the call-site level even though the functions themselves are declared safe, matching the broader `stdarch` convention for `#[target_feature]` intrinsics.

## Test and Build Signals

The in-file test module contains `#[simd_test]` coverage for every public function. Tests use fixed values based on `(10 << 40)`, `(11 << 40) + 4`, and `(12 << 40) + 3`, with expected high-half result `11030549757952` and low-half result `100055558127628`.

Masked tests use `K = 0b01101101` and compare against `_mm*_mask_blend_epi64` results. Zero-masked tests blend against zero vectors. The AVX IFMA variants are tested under `enable = "avxifma"`, while AVX-512 VL variants are tested under `enable = "avx512ifma,avx512vl"` and 512-bit variants under `enable = "avx512ifma"`.

Build-time/codegen signals come from `#[cfg_attr(test, assert_instr(vpmadd52huq))]` and `#[cfg_attr(test, assert_instr(vpmadd52luq))]`, which verify that high and low wrappers lower to the expected instruction families.
