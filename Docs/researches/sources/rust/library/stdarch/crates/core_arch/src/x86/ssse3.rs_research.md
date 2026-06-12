# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/ssse3.rs

## Purpose
This file implements x86 SSSE3 intrinsics for absolute value, byte shuffle/alignment, horizontal add/subtract, multiply-add, rounded high multiply, and sign operations on packed integer vectors.

## Important APIs/Data Structures
- Public APIs operate on `__m128i` and include `_mm_abs_epi8`, `_mm_abs_epi16`, `_mm_abs_epi32`, `_mm_shuffle_epi8`, `_mm_alignr_epi8`, `_mm_hadd_epi16`, `_mm_hadds_epi16`, `_mm_hadd_epi32`, `_mm_hsub_epi16`, `_mm_hsubs_epi16`, `_mm_hsub_epi32`, `_mm_maddubs_epi16`, `_mm_mulhrs_epi16`, and `_mm_sign_epi*`.
- Const implementations use lane types such as `i8x16`, `i16x8`, and `i32x4`.
- `_mm_alignr_epi8<const IMM8>` is the major immediate-form API and accepts an 8-bit immediate.

## Control Flow
Const-friendly operations are implemented through SIMD lane extraction, shuffles, comparisons, and arithmetic. Saturating or special hardware operations call LLVM externs such as `phaddsw`, `phsubsw`, `pmaddubsw`, `pmulhrsw`, and `psign*`. `_mm_alignr_epi8` builds the aligned result from the concatenation behavior using immediate-controlled byte selection.

## Dependencies
- Imports `crate::core_arch::{simd::*, x86::*}` and `crate::intrinsics::simd::*`.
- Uses `stdarch_test::assert_instr` in test builds.
- Relies on LLVM externs for operations that need precise SSSE3 instruction semantics.

## Integration Points
The module is re-exported by the x86 architecture module and used by tests and downstream users through `std::arch::x86`/`x86_64` style imports. Its tests use `#[simd_test(enable = "ssse3")]` and shared assertion helpers.

## Risks
- Signed absolute value edge cases, especially minimum negative values, must match packed instruction behavior.
- Saturating horizontal operations and multiply-add forms are easy to confuse with wrapping variants.
- `_mm_shuffle_epi8` zeroing behavior for control bytes with the high bit set is instruction-specific.
- Byte alignment depends on exact lane ordering in the emulated shuffle path.

## Test/Build Signals
The test module covers every public intrinsic family and uses `assert_instr` for mnemonics including `pabs*`, `pshufb`, `palignr`, `phadd*`, `phsub*`, `pmaddubsw`, `pmulhrsw`, and `psign*`. Passing SSSE3 simd tests confirms both generated instructions and reference outputs.
