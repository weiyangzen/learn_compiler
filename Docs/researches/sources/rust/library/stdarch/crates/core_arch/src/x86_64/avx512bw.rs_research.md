# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512bw.rs

## Purpose
This file implements x86_64 AVX-512BW mask conversion helpers between Rust integer values and AVX-512 64-bit mask registers.

## Important APIs/Data Structures
- `_cvtmask64_u64(a: __mmask64) -> u64` converts a 64-bit mask type to `u64`.
- `_cvtu64_mask64(a: u64) -> __mmask64` converts `u64` to the mask type.
- `__mmask64` is imported from the x86 module.

## Control Flow
Both functions are simple const casts guarded with `#[target_feature(enable = "avx512bw")]`. There are no extern calls or data-dependent branches.

## Dependencies
- Imports all x86 core architecture items with `use crate::core_arch::x86::*`.
- Tests use `assert_eq_const` and `stdarch_test::simd_test`.

## Integration Points
The file fills the x86_64-only AVX-512BW mask API surface and complements wider AVX-512 intrinsic modules that use `__mmask64` for byte/word lane masks.

## Risks
- The functions are simple, but API correctness depends on `__mmask64` remaining layout-compatible with `u64`.
- Feature gating must reflect AVX-512BW because 64-lane byte/word masks belong to that extension.

## Test/Build Signals
Two const simd tests under `#[simd_test(enable = "avx512bw")]` round-trip representative all-bits-set values. Build success also validates the stable `stdarch_x86_avx512` and const annotations.
