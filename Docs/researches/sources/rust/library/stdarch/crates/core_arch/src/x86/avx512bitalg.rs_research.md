# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bitalg.rs

## Purpose

This file exposes Rust `core_arch::x86` AVX-512 BITALG intrinsics. It implements packed byte/word population count wrappers and bit-shuffle-to-mask wrappers for 128-bit, 256-bit, and 512-bit vectors, matching the C `immintrin.h` intrinsic surface.

## Important APIs and Data Structures

- Population count APIs include `_mm512_popcnt_epi16`, `_mm256_popcnt_epi16`, `_mm_popcnt_epi16`, `_mm512_popcnt_epi8`, `_mm256_popcnt_epi8`, and `_mm_popcnt_epi8`.
- Each population count width has maskz and mask merge variants, using `__mmask32`, `__mmask16`, or `__mmask8` for 16-bit lanes and `__mmask64`, `__mmask32`, or `__mmask16` for 8-bit lanes.
- Bit-shuffle APIs include `_mm512_bitshuffle_epi64_mask`, `_mm256_bitshuffle_epi64_mask`, and `_mm_bitshuffle_epi64_mask`, plus masked variants that return `computed & k`.
- Public vector and mask types are `__m128i`, `__m256i`, `__m512i`, `__mmask8`, `__mmask16`, `__mmask32`, and `__mmask64`.
- Internal SIMD vectors are `i8x16`, `i8x32`, `i8x64`, `i16x8`, `i16x16`, and `i16x32`.
- The unsafe extern block binds LLVM `vpshufbitqmb` intrinsics for 128/256/512-bit bit-shuffle mask generation.

## Control Flow

- Population count wrappers convert `__m*` integer vectors to signed lane vectors with `as_i8x*` or `as_i16x*`, call `simd_ctpop`, and transmute the result back to `__m*i`.
- Maskz population count variants select between `simd_ctpop(...)` and the corresponding zero vector with `simd_select_bitmask`.
- Mask merge population count variants select between `simd_ctpop(...)` and `src.as_i*x*()` with `simd_select_bitmask`.
- Bit-shuffle base variants pass byte-vector views of the data and index vectors to the LLVM `bitshuffle_*` intrinsic and return the resulting mask.
- Bit-shuffle masked variants do not use `simd_select_bitmask`; they compute the base mask and bitwise-AND it with the input writemask.

## Dependencies

- Depends on `crate::core_arch::simd` vector lane types and `crate::core_arch::x86` public vector/mask types.
- Depends on `crate::intrinsics::simd::{simd_ctpop, simd_select_bitmask}` for portable SIMD population count and lane mask selection.
- Depends on `crate::mem::transmute` for converting between internal SIMD vectors and public architecture vector wrappers.
- Depends on LLVM intrinsic symbols `llvm.x86.avx512.vpshufbitqmb.{128,256,512}` for bit-shuffle mask generation.
- Test code depends on `stdarch_test::simd_test`, `stdarch_test::assert_instr`, `assert_eq_const`, and x86 vector constructors/assertions.

## Integration Points

- The APIs integrate into Rust's `stdarch` AVX-512 x86 module and mirror Intel intrinsic names and semantics.
- 512-bit population count and bit-shuffle wrappers require `#[target_feature(enable = "avx512bitalg")]`; 128-bit and 256-bit VL forms require `avx512bitalg,avx512vl`.
- Tests for 512-bit forms enable `avx512bitalg,avx512f`, while VL tests enable `avx512bitalg,avx512f,avx512vl`.
- Population count functions are `pub const fn` under `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, so they also integrate with ongoing const-evaluation support for x86 intrinsics.
- `assert_instr` attributes connect popcount APIs to `vpopcntw` or `vpopcntb`, and bit-shuffle APIs to `vpshufbitqmb`.

## Risks

- `simd_ctpop` operates on signed lane vector types, so correctness depends on bit-pattern interpretation rather than numeric signedness; tests explicitly allow overflowing literals because many constants are raw bit patterns.
- Mask type widths must match lane counts exactly. The API signatures encode the expected mask sizes, but implementation mistakes would affect inactive lane merge or zero behavior.
- Bit-shuffle semantics are delegated to LLVM intrinsics and use byte views of 64-bit groups, so index interpretation must remain aligned with Intel `vpshufbitqmb` semantics.
- Masked bit-shuffle variants use `computed & k`; this is correct for mask-returning intrinsics but differs from vector mask merge patterns elsewhere in the file.
- Target-feature gating must stay aligned with instruction requirements to avoid illegal instruction faults on CPUs lacking BITALG or VL support.

## Test and Build Signals

- The in-file test module covers unmasked, maskz, and mask merge population count for 8-bit and 16-bit lanes across 128/256/512-bit widths.
- Tests verify exact popcount vectors for simple powers, all-ones patterns, negative bit patterns, and mixed byte values.
- Bit-shuffle tests cover 128/256/512-bit masks and masked variants using known 64-bit data words and explicit expected mask composition.
- Many popcount tests are `const fn`, reinforcing the const-intrinsic contract in addition to runtime SIMD behavior.
- Build/codegen signals include `assert_instr(vpopcntw)`, `assert_instr(vpopcntb)`, and `assert_instr(vpshufbitqmb)`, plus successful linkage of the LLVM `vpshufbitqmb` intrinsic symbols.
