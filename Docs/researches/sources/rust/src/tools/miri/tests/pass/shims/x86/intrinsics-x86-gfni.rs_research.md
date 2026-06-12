# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-gfni.rs
## Purpose
This run-pass test validates Miri shims for GFNI intrinsics across 128-bit, 256-bit, and 512-bit vector widths. It compiles with `-C target-feature=+gfni,+avx512f`, checks runtime detection for GFNI and AVX512F, generates reference data in software, and compares hardware intrinsic results against those references.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Main SIMD types are `__m128i`, `__m256i`, and `__m512i`.
- Constants include `IDENTITY_BYTE`, `CONSTANT_BYTE`, `NUM_TEST_WORDS_*`, `NUM_TEST_ENTRIES`, `NUM_BYTES`, `AES_S_BOX`, and the AES S-box matrix used for inverse affine checks.
- Test helpers cover `_mm*_gf2p8mul_epi8`, `_mm*_gf2p8affine_epi64_epi8`, and `_mm*_gf2p8affineinv_epi64_epi8`.
- Utility helpers `load_m128i_word`, `load_m256i_word`, and `load_m512i_word` perform unaligned vector loads from generated arrays using `black_box` on pointers.
- Reference functions include `mulbyte`, `parity`, `mat_vec_multiply_affine`, `generate_affine_mul_test_data`, `generate_inv_tests_data`, and `generate_byte_mul_test_data`.

## Control Flow
`main()` generates byte multiplication data, affine data for identity and constant immediates, and inverse test data. It then calls 512-bit, 256-bit, and 128-bit multiplication tests; 512-bit, 256-bit, and 128-bit affine tests; and 512-bit, 256-bit, and 128-bit affine-inverse tests. Each vector-width helper iterates over generated words, loads the corresponding input and expected vectors, calls the target intrinsic, and compares exact integer vector bits. The reference data is built from finite-field multiplication and affine matrix-vector multiplication in GF(2), with the AES S-box table used as an additional inverse-affine oracle.

## Dependencies
- Requires `//@only-target: x86_64 i686` and `//@compile-flags: -C target-feature=+gfni,+avx512f`.
- The 256-bit helpers require AVX in their `#[target_feature]` attributes, and the load/assert helpers are separately gated for SSE2, AVX, or AVX512F.
- Uses `std::hint::black_box` to keep load pointers opaque and `std::mem::{size_of, transmute}` for word offsets and exact comparisons.
- The test is self-contained; all software reference implementations and tables are in this file.

## Integration Points
This file is an integration point between Miri's GFNI shims, AVX/AVX512 vector loading shims, and finite-field semantics. Unlike many literal-only intrinsic tests, it computes expected data locally, which broadens coverage across 256 byte values and multiple vector widths. It also checks that immediate constants are interpreted consistently for identity and constant affine transforms.

## Risks
- GFNI semantics are bit-level and endian-sensitive; matrix byte order, parity calculation, and lane grouping must match Intel intrinsic definitions.
- The load helpers use computed byte offsets and unaligned loads; mistakes can look like GFNI arithmetic failures.
- The test relies on local software references. If a reference helper is changed incorrectly, the test can either fail valid shim behavior or stop detecting invalid behavior.
- Feature gating is mixed: GFNI, AVX, AVX512F, and SSE2 all appear in helper annotations.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686` with GFNI and AVX512F target features.
- Expected runtime signal: GFNI and AVX512F feature detection succeeds, generated reference data is consumed without panics, and all vector comparisons pass.
- Failures are useful signals for GFNI multiplication, affine transform immediates, inverse affine behavior, vector-width-specific loading, or exact bit-lane ordering.
