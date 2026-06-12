# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx.rs

## Purpose
This file adds x86_64-specific AVX intrinsics for inserting and extracting 64-bit lanes in `__m256i` vectors.

## Important APIs/Data Structures
- `_mm256_insert_epi64<const INDEX>(a: __m256i, i: i64) -> __m256i` inserts a 64-bit value into one of four lanes.
- `_mm256_extract_epi64<const INDEX>(a: __m256i) -> i64` extracts one of four 64-bit lanes.
- Uses `__m256i` and the internal `i64x4` lane view.

## Control Flow
Both functions validate `INDEX` as a 2-bit immediate. Insert uses `simd_insert!` on `a.as_i64x4()` and transmutes back to `__m256i`; extract uses `simd_extract!` on the same lane view. The functions are const-annotated and gated with `#[target_feature(enable = "avx")]`.

## Dependencies
- Imports `crate::{core_arch::x86::*, mem::transmute}`.
- Uses compiler SIMD macros `simd_insert!` and `simd_extract!`.
- Test builds use shared x86 vector assertion helpers.

## Integration Points
These APIs exist in the x86_64 module because 64-bit lane insert/extract relies on 64-bit register support. The x86 test helper file re-exports these implementations for x86_64 and provides 32-bit polyfills for test portability.

## Risks
- Lane index validation must remain exactly two bits.
- Lane ordering must match Intel intrinsic numbering and `_mm256_set*` expectations.
- The AVX target feature is required even though the data type is integer, because the operation addresses a 256-bit YMM register.

## Test/Build Signals
Two `#[simd_test(enable = "avx")]` tests validate insert and extract results. Passing const tests and vector equality checks show correct lane behavior.
