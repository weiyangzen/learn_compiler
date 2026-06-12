# Research: sources/rust/src/tools/miri/tests/pass/shims/x86/intrinsics-x86-vpclmulqdq.rs

## Purpose
This pass test validates carry-less multiply intrinsics for VPCLMULQDQ under AVX512 and AVX revisions.

## Important APIs/data structures
Important APIs include `_mm512_clmulepi64_epi128`, `_mm256_clmulepi64_epi128`, known-answer test helpers, and vector equality helpers for `__m512i` and `__m256i`. File-local definitions include `main`, `verify_kat_pclmul`, `verify_512_helper`, `verify_256_helper`, `test_mm512_clmulepi64_epi128`, `test_mm256_clmulepi64_epi128`, `assert_eq_m512i`, `assert_eq_m256i`.

## Control flow
Control flow starts at `main`, then calls or exercises `main`, `verify_kat_pclmul`, `verify_512_helper`, `verify_256_helper`, `test_mm512_clmulepi64_epi128`, `test_mm256_clmulepi64_epi128`, `assert_eq_m512i`, `assert_eq_m256i`; assertions and panic behavior encode the expected interpreter result.

## Dependencies
Direct dependencies include `use std::arch::x86::*;`, `use std::arch::x86_64::*;`, `use std::mem::transmute;`.

## Integration points
Integration point is the Miri pass-test suite; header directives select target, revisions, and interpreter flags, while assertions define the semantic contract.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively; target-specific flags and cfgs must remain aligned with the intended architecture.

## Test/build signals
Build/test signals are embedded in the test header: `//@revisions: avx512 avx`, `//@only-target: x86_64 i686`, `//@[avx512]compile-flags: -C target-feature=+vpclmulqdq,+avx512f`, `//@[avx]compile-flags: -C target-feature=+vpclmulqdq,+avx2`, `#![allow(overflowing_literals)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
