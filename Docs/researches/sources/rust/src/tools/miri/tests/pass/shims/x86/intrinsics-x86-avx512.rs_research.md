# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-avx512.rs
## Purpose
This run-pass test validates Miri shims for selected AVX-512 intrinsic families. It compiles with AVX512F, AVX512VL, AVX512BW, AVX512BITALG, AVX512VPOPCNTDQ, AVX512VNNI, and AVX512VBMI enabled, then checks runtime detection for each feature before testing 512-bit, 256-bit, and 128-bit forms where available.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Main SIMD types are `__m512i`, `__m256i`, and `__m128i`.
- Top-level test groups are `test_avx512`, `test_avx512bw`, `test_avx512bitalg`, `test_avx512vpopcntdq`, `test_avx512ternarylogic`, `test_avx512vnni`, and `test_avx512vbmi`.
- Assertion helpers `assert_eq_m512i`, `assert_eq_m256i`, and `assert_eq_m128i` transmute integer vectors to `u64` arrays for exact comparison.
- Test data is built directly with vector constructors such as `_mm512_set_epi8`, `_mm512_set_epi16`, `_mm512_set_epi32`, and `_mm512_set_epi64`.

## Control Flow
`main()` checks all required AVX-512 feature bits and calls the feature-group helpers. `test_avx512()` covers `_mm512_sad_epu8`, `_mm512_maddubs_epi16`, `_mm512_madd_epi16`, `permutexvar`, `permutex2var`, and byte shuffle behavior. `test_avx512bitalg()` and `test_avx512vpopcntdq()` cover byte, word, dword, and qword popcount variants across 512-bit, 256-bit, and 128-bit widths. `test_avx512ternarylogic()` validates immediate-controlled ternary logic. `test_avx512vnni()` checks `_mm512_dpbusd_epi32`. `test_avx512bw()` covers signed and unsigned packing from wider to narrower lanes. `test_avx512vbmi()` validates `_mm512_permutex2var_epi8` with broad lane-selection cases.

## Dependencies
- Requires the run-pass harness to apply `-C target-feature=+avx512f,+avx512vl,+avx512bw,+avx512bitalg,+avx512vpopcntdq,+avx512vnni,+avx512vbmi`.
- Depends on AVX-512 intrinsics exposed through `std::arch`.
- Uses `std::mem::transmute` for exact vector equality.
- Contains no external fixtures; all inputs and expected outputs are in this source file.

## Integration Points
This file is the Miri pass-test surface for AVX-512 shim behavior across multiple optional feature sets. It integrates runtime feature detection with per-helper `#[target_feature]` gates so a failure can be associated with the specific AVX-512 extension being tested. The 128-bit and 256-bit AVX512VL forms also check that narrower-width AVX-512 operations route through the same semantics as the 512-bit versions.

## Risks
- AVX-512 has multiple optional feature dependencies; an intrinsic can require more than AVX512F, so feature gating drift can make the test compile or run under the wrong assumptions.
- Permute and ternary-logic operations are immediate or index-bit driven; off-by-one lane selection and high-bit source selection mistakes are likely failure modes.
- Packing and multiply-add tests depend on exact signedness, widening, saturation, and wrapping rules.
- Popcount variants cover different element widths; conflating byte, word, dword, and qword lanes would produce plausible but incorrect totals.

## Test/Build Signals
- Primary command signal: run as a Miri pass test for `x86_64` or `i686` with the listed AVX-512 target features.
- Expected runtime signal: all AVX-512 feature-detection assertions pass, then all vector equality assertions pass.
- Failures identify shim gaps in AVX-512 lane selection, optional feature handling, saturation, popcount width, ternary logic immediates, or VNNI multiply-accumulate semantics.
