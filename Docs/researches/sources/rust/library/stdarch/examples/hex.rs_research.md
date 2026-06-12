# Research: sources/rust/library/stdarch/examples/hex.rs

## Purpose

This file demonstrates runtime dispatch from a portable hex encoder to architecture-optimized implementations. It encodes stdin bytes as lowercase hexadecimal, using AVX2 or SSE4.1 on x86/x86_64, SIMD128 on wasm32, and a scalar fallback everywhere else.

## Important APIs/Data Structures

- `main` reads all stdin, allocates a destination buffer twice the input length, calls `hex_encode`, and prints the resulting string.
- `hex_encode` validates destination capacity and dispatches to the best available target implementation.
- `hex_encode_avx2` processes 32-byte chunks with AVX2 intrinsics and falls back to SSE4.1 for the tail.
- `hex_encode_sse41` processes 16-byte chunks with SSE4.1 intrinsics and falls back to scalar for the tail.
- `hex_encode_simd128` is wasm32-only and processes 16-byte chunks using wasm SIMD.
- `hex_encode_fallback` uses a static lookup table for portable scalar encoding.
- Test helper `test` compares fallback, dispatcher, and available target-specific functions.
- Bench helper `doit` measures encoder functions over small and large random inputs.

## Control Flow

The dispatcher first checks output capacity and returns the required length on failure. On x86/x86_64 it uses runtime feature detection, preferring AVX2 over SSE4.1. On wasm32 it calls the SIMD128 implementation. Otherwise it calls the scalar fallback.

Each vector implementation splits bytes into low and high nibbles, compares nibbles with 9 to choose between ASCII digit and `a` offset, interleaves high/low hex characters back into source order, stores complete vector chunks, and delegates remaining bytes to the next narrower implementation or fallback. All implementations return `&str` by using unchecked UTF-8 conversion after writing only ASCII bytes.

The tests cover empty, large zero-filled, odd-length, and mixed data cases, plus quickcheck properties comparing optimized paths to the fallback when CPU features are present. Benches run default, fallback, and feature-gated x86 implementations.

## Dependencies

- `core_arch::arch::x86` or `x86_64` supplies AVX2/SSE4.1 intrinsics.
- `core_arch::arch::wasm32` supplies SIMD128 intrinsics for wasm.
- `std::is_x86_feature_detected` gates x86 runtime dispatch.
- `quickcheck` supplies property tests.
- `rand` and unstable `test` support benchmarks.
- Nightly/internal feature gates include `stdarch_internal` on x86-family targets and `test` for benches.

## Integration Points

- Registered as default `hex` binary in `examples/Cargo.toml`.
- Acts as a practical example of safe public dispatch wrapping unsafe SIMD internals.
- x86 optimized functions are compiled only for x86/x86_64 and called only after feature detection.
- wasm SIMD path is compiled only for `target_arch = "wasm32"`.
- The scalar fallback is both production fallback and correctness oracle for tests.

## Risks

- `src.len().checked_mul(2).unwrap()` can panic on theoretical length overflow.
- Vector functions rely on destination-size assertions and unchecked UTF-8; correctness depends on all stores writing valid ASCII for exactly the returned range.
- `hex_encode_avx2` delegates its tail to SSE4.1, which is normally implied by AVX2 on x86 but is still an architectural assumption encoded in the example.
- The quickcheck `sse41_equals_fallback` property checks `avx2` availability before running SSE4.1, so machines with SSE4.1 but not AVX2 skip that direct property.
- wasm32 dispatch unconditionally calls SIMD128 in the wasm cfg block, so build/runtime assumptions must ensure SIMD128 support.

## Test/Build Signals

- Manual run from the header: `echo test | cargo +nightly run --release hex`, expecting `746573740a`.
- Unit tests cover selected inputs and optimized-vs-fallback equivalence.
- Quickcheck properties compare dispatcher, AVX2, and SSE4.1 results to fallback under feature gates.
- Benches are available with nightly `cargo +nightly bench --example hex -p stdarch`.
- Build requires the examples manifest dependencies and target-specific intrinsic availability.
