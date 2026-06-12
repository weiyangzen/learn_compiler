# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512vpopcntdq.rs

## Purpose

This file implements AVX-512 VPOPCNTDQ intrinsics for counting set bits in packed 32-bit and 64-bit integer lanes. It exposes Intel-compatible `_mm*`, `_mm256*`, and `_mm512*` functions, with unmasked, writemask, and zeromask variants for both doubleword and quadword lanes.

The implementation is intentionally expressed through Rust SIMD operations, using `simd_ctpop` for per-lane population count and `simd_select_bitmask` for mask handling. The wrappers are stable under `stdarch_x86_avx512` and many are const-capable under the unstable `stdarch_const_x86` feature.

## Important APIs and Data Structures

The public API families are `_mm512_popcnt_epi32`, `_mm256_popcnt_epi32`, `_mm_popcnt_epi32`, and their `_mask_` and `_maskz_` forms, plus the corresponding `_epi64` functions. `__m512i`, `__m256i`, and `__m128i` are the public vector wrappers. Masks use `__mmask16` for 16 packed `i32` lanes in a 512-bit vector and `__mmask8` for all smaller lane counts or for 64-bit lanes.

Internal lane vectors include `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, and `i64x2`. Zero-mask variants use typed zero vectors such as `i32x16::ZERO` or `i64x8::ZERO`; writemask variants preserve lanes from the `src` vector.

## Control Flow

Each unmasked wrapper converts the input vector to the appropriate signed lane vector, applies `simd_ctpop`, and transmutes the result back to the public integer vector wrapper. For signed lane inputs, population count still operates on the bit pattern, so negative values produce counts such as 32 or 64 for all-ones lanes.

Masked wrappers are one expression around the same primitive operation. Writemask forms select between `simd_ctpop(a)` and `src` lanes. Zeromask forms select between `simd_ctpop(a)` and a zero lane vector. There are no unsafe pointer operations and no explicit extern LLVM declarations in this file.

Target features encode width support: 512-bit forms require `avx512vpopcntdq`, while 128-bit and 256-bit forms also require `avx512vl`. The tests often include `avx512f` in their `simd_test` enable strings because constructors and comparison helpers may require base AVX-512 support.

## Dependencies

The file imports x86 wrapper and mask types from `crate::core_arch::x86`, lane vector types from `crate::core_arch::simd::*`, `simd_ctpop` and `simd_select_bitmask` from `crate::intrinsics::simd`, and `transmute` from `crate::mem`.

Test-only dependencies are `stdarch_test::assert_instr`, `stdarch_test::simd_test`, and vector assertion helpers from the x86 test support. There is no local `unsafe extern` block because codegen depends on LLVM recognizing `simd_ctpop` under the enabled target features.

## Integration Points

This module integrates with the public x86 stdarch module by matching Intel intrinsic names and mask semantics. Its functions are expected to lower to VPOPCNTD or VPOPCNTQ instructions when compiled with the annotated features, and the `assert_instr` annotations check those mnemonics.

It also integrates with Rust const-evaluation work for stdarch: every public function is marked `pub const fn` with `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, so changes must keep the bodies compatible with const contexts.

## Risks

The central risk is mask lane mapping. The same `__mmask8` type is used for two 64-bit lanes, four 64-bit lanes, eight 64-bit lanes, four 32-bit lanes, and eight 32-bit lanes, so only a subset of mask bits may be consumed. A mismatch between lane type and mask width would silently preserve or zero the wrong lanes.

Another risk is instruction selection. Although the implementation uses generic `simd_ctpop`, the public API promises AVX-512 VPOPCNTDQ behavior and the tests expect `vpopcntd` or `vpopcntq`. Backend changes could still compute the right value but fail the codegen signal if they lower to another sequence.

Const stabilization increases compatibility pressure: the implementation must avoid operations that cannot be evaluated in const contexts once the feature is relied upon by tests.

## Test and Build Signals

The test module exercises all 18 public functions. Test data includes zero, one, negative all-ones, negative nontrivial values, and large positive bit patterns to verify counts across signed representations. Mask tests use high-bit masks such as `0xFF_00`, `0xF0`, `0xE`, and `0x2` to check lane preservation and zeroing.

Instruction assertions on wrappers expect `vpopcntd` for 32-bit lanes and `vpopcntq` for 64-bit lanes. Behavioral tests are written as `const fn` where possible, providing a const-evaluation signal. No project build was run for this report; findings are from direct inspection of the listed source file only.
