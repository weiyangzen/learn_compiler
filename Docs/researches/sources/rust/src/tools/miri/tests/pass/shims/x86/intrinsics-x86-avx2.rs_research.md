# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-avx2.rs
## Purpose
This run-pass test validates Miri shims for AVX2 intrinsics on `x86_64` and `i686`. It compiles with `-C target-feature=+avx2`, checks AVX2 feature detection, and then covers integer vector operations, gathers, maskload/maskstore, packing, permutation, byte shuffle/sign operations, and scalar-count plus variable-count shifts.

## Important APIs/Data Structures
- Architecture intrinsics come from `std::arch::x86::*` or `std::arch::x86_64::*`.
- Main SIMD types are 128-bit and 256-bit `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, and `__m256i`.
- `test_avx2()` is the central test driver and contains nested helpers for each intrinsic family.
- Local assertion helpers compare vector bit patterns after transmuting to arrays.
- `Unaligned<T>` provides deliberately misaligned pointer storage for integer maskload and maskstore tests.
- `_mm_setr_epi64x` is provided locally to construct little-endian lane-ordered 64-bit integer vectors.

## Control Flow
`main()` checks `is_x86_feature_detected!("avx2")`, enters `unsafe`, and calls `test_avx2()`. The test body runs nested helpers in a fixed sequence. It starts with absolute-value and horizontal add/subtract operations, including wrapping and saturating overflow behavior. It then exercises all AVX2 gather shapes across `i32` and `i64` indices, integer and floating payloads, 128-bit and 256-bit results, and masked versus unmasked variants. Later sections cover integer maskload/maskstore, multiply-add and multiply-round instructions, packing and unsigned/signed saturation, lane permutes, SAD, byte shuffle, sign operations, immediate-count shifts, and variable-count shifts.

## Dependencies
- Requires run-pass support for `//@only-target: x86_64 i686` and `//@compile-flags: -C target-feature=+avx2`.
- Depends on AVX2 intrinsics plus supporting SSE/SSE2/AVX constructors and comparisons.
- Uses `std::mem::transmute` to compare exact SIMD bit patterns.
- All fixtures are local literals or stack arrays; no neighboring test modules are imported.

## Integration Points
This file exercises Miri's AVX2 shim layer and its memory model for gathers and masked memory operations. It shares the same style as the AVX and SSE tests: compile-time feature enabling, runtime feature detection, `#[target_feature]` helper scopes, and local bit-exact assertion helpers. The gather tests are especially important integration points between SIMD shims and Miri's pointer/address evaluation.

## Risks
- Gather and masked gather semantics combine vector masks, scale factors, index widths, and memory reads; incorrect lane activation or pointer scaling can pass simpler arithmetic tests but fail here.
- Saturating, wrapping, and high-half multiply operations are sensitive to signedness and widening order.
- Shift tests must respect x86 behavior for counts beyond element widths, including differences between immediate, scalar vector-count, and per-lane variable-count forms.
- Byte shuffle and permute tests depend on exact lane ordering and on high-bit zeroing behavior for shuffle control bytes.

## Test/Build Signals
- Primary command signal: run as a Miri pass test on `x86_64` or `i686` with `-C target-feature=+avx2`.
- Expected runtime signal: AVX2 feature detection succeeds and every assertion in `test_avx2()` passes.
- Failures usually indicate a SIMD shim bug in lane order, signedness, overflow mode, masked memory access, gather address calculation, or shift-count handling.
