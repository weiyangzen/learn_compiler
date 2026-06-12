# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-sse3-ssse3.rs
## Purpose
This run-pass test validates Miri shims for SSE3 and SSSE3 intrinsics on `x86_64` and `i686`. It compiles with `-C target-feature=+ssse3`, relying on SSSE3 to imply SSE3, and tests horizontal floating-point arithmetic, unaligned integer load, absolute value, byte shuffle, horizontal integer add/subtract, multiply-add, rounded multiply, and sign operations.

## Important APIs/Data Structures
- Architecture imports come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Main SIMD types are `__m128`, `__m128d`, and `__m128i`.
- Top-level helpers are `test_sse3()` and `test_ssse3()`.
- Shared assertion helpers `assert_eq_m128`, `assert_eq_m128d`, and `assert_eq_m128i` compare vectors; integer vectors are transmuted to `[u64; 2]`.
- The file imports `core::mem::transmute` for exact integer SIMD comparison.

## Control Flow
`main()` asserts detection for both `sse3` and `ssse3`, then calls `test_sse3()` and `test_ssse3()` under `unsafe`. `test_sse3()` checks `_mm_addsub_ps`, `_mm_addsub_pd`, horizontal add/sub for `ps` and `pd`, and `_mm_lddqu_si128`. `test_ssse3()` checks absolute-value intrinsics, `_mm_shuffle_epi8` including high-bit zeroing and wrapped indices, wrapping versus saturating horizontal integer add/subtract, `_mm_maddubs_epi16` widening and saturation, `_mm_mulhrs_epi16` extreme values, and `_mm_sign_epi8/_epi16/_epi32`.

## Dependencies
- Requires `//@only-target: x86_64 i686` and `//@compile-flags: -C target-feature=+ssse3`.
- Depends on SSE, SSE2, SSE3, and SSSE3 intrinsics exposed through `std::arch`.
- Uses local helper functions only; no external test fixtures are imported.
- The runtime `sse3` assertion depends on the feature implication from SSSE3.

## Integration Points
This file bridges the lower-level SSE/SSE2 tests and later AVX integer tests. It is especially relevant for Miri shims that share implementations between 128-bit SSSE3 operations and wider AVX2 counterparts, such as absolute value, shuffle, horizontal add/subtract, multiply-add unsigned bytes, rounded multiply, and sign operations.

## Risks
- SSSE3 byte shuffle depends on high-bit zeroing and low-nibble indexing; incorrect signed interpretation of control bytes can break it.
- Horizontal operations have nontrivial lane pairing and must distinguish wrapping from saturating variants.
- `_mm_maddubs_epi16` mixes unsigned bytes with signed bytes before saturating to signed 16-bit results.
- The test assumes `+ssse3` implies SSE3 for runtime detection; feature-detection changes must preserve that relationship.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686` with `-C target-feature=+ssse3`.
- Expected runtime signal: both SSE3 and SSSE3 feature detection succeed and all vector assertions pass.
- Failures indicate problems in feature implication, horizontal lane ordering, saturation/wrapping, byte shuffle control handling, or SSSE3 signedness semantics.
