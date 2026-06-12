# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512cd.rs

## Purpose

This file implements Rust `core_arch` x86 intrinsics for the AVX-512CD conflict-detection feature set and its AVX-512VL-width variants. It exposes public wrappers for mask-to-vector broadcasts, packed conflict detection, and packed leading-zero-count operations across 512-bit, 256-bit, and 128-bit vector widths.

The module is intentionally thin: most functions map directly to one hardware operation or compose a base operation with AVX-512 mask semantics. Public API documentation links each wrapper to the corresponding Intel intrinsic entry, and attributes preserve Rust stability, target-feature, const-evaluation, and instruction-assertion metadata.

## Important APIs and Data Structures

- Broadcast APIs:
  - `_mm512_broadcastmw_epi32`, `_mm256_broadcastmw_epi32`, `_mm_broadcastmw_epi32` broadcast a `__mmask16` into 32-bit integer lanes.
  - `_mm512_broadcastmb_epi64`, `_mm256_broadcastmb_epi64`, `_mm_broadcastmb_epi64` broadcast a `__mmask8` into 64-bit integer lanes.
- Conflict-detection APIs:
  - `_mm512_conflict_epi32`, `_mm256_conflict_epi32`, `_mm_conflict_epi32` operate on packed `i32` lanes.
  - `_mm512_conflict_epi64`, `_mm256_conflict_epi64`, `_mm_conflict_epi64` operate on packed `i64` lanes.
  - Each conflict family includes unmasked, merge-masked, and zero-masked forms.
- Leading-zero-count APIs:
  - `_mm512_lzcnt_epi32`, `_mm256_lzcnt_epi32`, `_mm_lzcnt_epi32` count leading zeros in packed 32-bit lanes.
  - `_mm512_lzcnt_epi64`, `_mm256_lzcnt_epi64`, `_mm_lzcnt_epi64` count leading zeros in packed 64-bit lanes.
  - Each lzcnt family includes unmasked, merge-masked, and zero-masked forms.
- Vector and mask types come from `crate::core_arch::x86::*`, notably `__m512i`, `__m256i`, `__m128i`, `__mmask16`, and `__mmask8`.
- Internal SIMD vector views such as `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, and `i64x2` are used for LLVM intrinsic calls, `simd_ctlz`, `simd_select_bitmask`, and zero-vector constants.
- The file declares unsafe extern bindings to LLVM AVX-512 conflict intrinsics:
  - `llvm.x86.avx512.conflict.d.{512,256,128}`
  - `llvm.x86.avx512.conflict.q.{512,256,128}`

## Control Flow

The implementation is mostly straight-line intrinsic wrapping:

1. Broadcast functions cast the input mask to `i32` or `i64` and delegate to existing set-all-lanes helpers such as `_mm512_set1_epi32`, `_mm256_set1_epi64x`, and `_mm_set1_epi64x`.
2. Unmasked conflict functions convert the opaque integer vector to a lane-typed SIMD vector with methods such as `as_i32x16()` or `as_i64x4()`, call the matching LLVM intrinsic binding, and `transmute` the lane vector back to the public vector type.
3. Merge-masked conflict functions compute the unmasked conflict result, then call `simd_select_bitmask(k, computed, src)` so inactive lanes preserve the caller-provided source vector.
4. Zero-masked conflict functions compute the unmasked conflict result, then call `simd_select_bitmask(k, computed, ZERO)` so inactive lanes become zero.
5. Unmasked lzcnt functions call `simd_ctlz` on the lane-typed vector and transmute the lane counts back to `__m*` public vector types.
6. Merge- and zero-masked lzcnt functions reuse the corresponding unmasked lzcnt function, then apply the same `simd_select_bitmask` pattern as conflict detection.

There is no branching beyond target-feature dispatch enforced by attributes and test macro expansion. Mask behavior is expressed through SIMD selection rather than explicit loops.

## Dependencies

- `crate::core_arch::{simd::*, x86::*}` supplies SIMD vector aliases, public x86 vector and mask types, constructors, vector view methods, and equality helpers used in tests.
- `crate::intrinsics::simd::*` supplies generic SIMD operations such as `simd_select_bitmask` and `simd_ctlz`.
- `core::mem::transmute` is available through the imported architecture support surface and is used to reinterpret same-width SIMD representations.
- LLVM supplies the conflict-detection backend through explicit `#[link_name]` extern functions.
- `stdarch_test::assert_instr` is used under `#[cfg(test)]` to assert generated instruction mnemonics such as `vpconflictd`, `vpconflictq`, `vplzcntd`, `vplzcntq`, and generic `vpbroadcast`.
- `stdarch_test::simd_test` is used by the embedded test module to run each test only when the requested CPU features are available.

## Integration Points

- The file is part of `core_arch`'s x86 intrinsic surface and is consumed by higher-level `std::arch`/`core::arch` exports for x86 targets.
- All public functions are gated with `#[target_feature(enable = "avx512cd")]`; 128-bit and 256-bit variants also require `avx512vl`.
- Stable public API metadata is attached with `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`.
- Most non-conflict operations are also marked `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, allowing const-context testing and future const intrinsic support.
- The mask semantics match the standard AVX-512 naming convention: `_mask_` forms merge with `src`, while `_maskz_` forms zero inactive lanes.
- The unsafe LLVM extern block is the integration boundary where Rust intrinsic wrappers depend on backend intrinsic names and lane type signatures.

## Risks

- The safety of `transmute` depends on exact size and layout compatibility between public vector wrapper types and internal lane vectors. A type-layout change elsewhere in `core_arch` would affect many functions in this file.
- Mask width must match the active lane count. The 512-bit `epi32` APIs use `__mmask16`; most other families use `__mmask8`, even where only two or four lanes are active. Incorrect mask type or lane interpretation would silently produce wrong merge/zero behavior.
- The broadcast wrappers use set-all-lanes helpers rather than direct LLVM mask-broadcast intrinsics. The instruction assertions currently check `vpbroadcast` with comments noting more specific expected mnemonics such as `vpbroadcastmw2d` and `vpbroadcastmb2q`; this may hide instruction-selection drift.
- Conflict detection depends on named LLVM intrinsics. Backend renames, signature changes, or target-feature mismatches would break code generation rather than Rust-level type checking alone.
- `simd_ctlz` semantics for signed lane vectors are relied on to represent integer leading-zero count correctly; changing lane signedness or the generic intrinsic contract would affect lzcnt results.
- Tests use simple repeated-lane examples and all-zero or all-one masks. They validate core behavior but do not cover mixed masks, non-repeated data patterns, or every edge value such as zero inputs for lzcnt.

## Test and Build Signals

- The file contains an embedded `#[cfg(test)] mod tests` with `stdarch_test::simd_test` coverage for each public intrinsic family and vector width.
- Broadcast tests are `const fn` tests that compare mask broadcast results against existing set-all-lanes constructors.
- Conflict tests construct vectors of repeated `1` values and assert that each lane reports conflicts with lower-index lanes through expected bit vectors. Merge-masked tests verify that a zero mask preserves `src`; zero-masked tests verify that a zero mask returns a zero vector.
- Lzcnt tests check representative values such as `1` and `2`, expecting `31` or `30` for 32-bit lanes and `63` or `62` for 64-bit lanes. Masked variants check both inactive-lane preservation/zeroing and fully active masks.
- Instruction-generation checks are attached to public functions via `#[cfg_attr(test, assert_instr(...))]`, providing compile-time evidence that wrappers lower to the intended AVX-512 instruction families.
- I did not run the full Rust/stdarch test suite for this research item. The relevant local signal is the source-level test coverage and the target-feature gating visible in this file.
