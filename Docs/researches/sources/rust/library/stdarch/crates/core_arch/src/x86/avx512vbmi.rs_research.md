# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512vbmi.rs

## Purpose

This file exposes Rust `core_arch::x86` wrappers for AVX-512 VBMI byte-level permutation and multishift intrinsics. It implements three related API families across 512-bit, 256-bit, and 128-bit vector widths: two-source byte permutes, one-source byte permutes, and per-64-bit-lane byte multishifts.

The 512-bit functions require `avx512vbmi`. The 256-bit and 128-bit forms require `avx512vbmi,avx512vl`. All public wrappers are stabilized under `stdarch_x86_avx512` since Rust 1.89.

## Important APIs and Data Structures

- Public vector types: `__m512i`, `__m256i`, and `__m128i`.
- Internal SIMD lane types: `i8x64`, `i8x32`, and `i8x16`, used to call LLVM byte-vector intrinsics.
- Mask types: `__mmask64` for 512-bit byte lanes, `__mmask32` for 256-bit byte lanes, and `__mmask16` for 128-bit byte lanes.
- Two-source permute APIs: `_mm512_permutex2var_epi8`, `_mm256_permutex2var_epi8`, `_mm_permutex2var_epi8`, and their `mask`, `maskz`, and `mask2` variants.
- One-source permute APIs: `_mm512_permutexvar_epi8`, `_mm256_permutexvar_epi8`, `_mm_permutexvar_epi8`, and their `mask` and `maskz` variants.
- Multishift APIs: `_mm512_multishift_epi64_epi8`, `_mm256_multishift_epi64_epi8`, `_mm_multishift_epi64_epi8`, and their `mask` and `maskz` variants.
- LLVM intrinsic bindings:
  - `llvm.x86.avx512.vpermi2var.qi.{512,256,128}`
  - `llvm.x86.avx512.permvar.qi.{512,256,128}`
  - `llvm.x86.avx512.pmultishift.qb.{512,256,128}`

The file uses `transmute` to convert between public integer vector wrapper types and signed byte SIMD vectors. It uses `as_i8x64`, `as_i8x32`, and `as_i8x16` methods for typed access to byte lanes before calling the LLVM intrinsics or applying masks.

## Control Flow

Unmasked two-source permute wrappers convert `a`, `idx`, and `b` to byte vectors, call the appropriate `vpermi2b` LLVM intrinsic for the vector width, and transmute the result back to the public integer vector type.

Masked two-source permutes first call the corresponding unmasked wrapper. The `mask` variants merge the computed permute with the first source vector `a`. The `maskz` variants merge with an all-zero byte vector. The `mask2` variants merge with `idx`, matching the Intel intrinsic family where the index operand is also the merge destination.

One-source permute wrappers call the appropriate `vpermb` intrinsic. Their masked variants compute the permute, then select between the result and `src`; zero-masked variants select between the result and an all-zero byte vector.

Multishift wrappers call the appropriate `vpmultishiftqb` intrinsic. The masked and zero-masked forms use the same pattern as one-source permutes: compute first, then use `simd_select_bitmask` to merge with `src` or zero. There is no data-dependent branching in the Rust wrappers beyond mask selection.

## Dependencies

- Imports SIMD lane types and x86 vector wrappers from `crate::core_arch::{simd::*, x86::*}`.
- Imports SIMD intrinsics, including `transmute` and `simd_select_bitmask`, from `crate::intrinsics::simd::*`.
- Binds directly to LLVM x86 AVX-512 VBMI intrinsics through `unsafe extern "C"` declarations and `#[link_name]`.
- Test code depends on `stdarch_test::simd_test`, `stdarch_test::assert_instr`, x86 vector constructors such as `_mm512_set_epi8`, and equality helpers such as `assert_eq_m512i`, `assert_eq_m256i`, and `assert_eq_m128i`.

## Integration Points

This module integrates into the wider x86 intrinsic API by providing the Rust names that mirror Intel intrinsic names. The wrappers preserve Intel-style operand ordering, including the distinct `mask2` forms where `idx` is the passthrough operand.

The backend integration point is LLVM: the Rust wrappers do not implement the byte permutation or multishift algorithms themselves. Instead they present typed Rust APIs over LLVM intrinsics and rely on LLVM to lower them to `vpermi2b`/`vpermt2b`, `vpermb`, and `vpmultishiftqb` instructions as appropriate.

The mask integration is implemented in Rust with `simd_select_bitmask`, making merge and zero behavior explicit at the wrapper level. The `assert_instr` annotations and `simd_test` tests connect this file to the stdarch codegen and runtime validation harness.

## Risks

- Several unmasked and zero-masked `permutex2var` wrappers carry comments noting that `assert_instr(vperm)` should be `vpermi2b`. This indicates an instruction matching limitation or unresolved codegen assertion detail in the tests.
- The two-source permute family has three subtly different merge destinations: `a` for `mask`, zero for `maskz`, and `idx` for `mask2`. Mixing these up would compile cleanly but break intrinsic semantics.
- The file depends on exact vector-width matching between `__m*i` wrappers, `i8x*` lane vectors, mask widths, and LLVM link names. A mismatch can produce wrong codegen or ABI issues.
- `transmute` and unsafe extern bindings are unavoidable here but make type-level correctness important. The wrappers assume all involved vector representations are layout-compatible.
- The test data focuses on representative selectors and all-zero/all-one masks. Partial-mask coverage exists in other families only if specific tests include nontrivial masks; regressions in arbitrary mask-bit positions could be missed if tests are simplified.

## Test and Build Signals

The in-file test module contains runtime `#[simd_test]` coverage for all public wrappers: 12 two-source permute functions, 9 one-source permute functions, and 9 multishift functions. The 512-bit tests run with `enable = "avx512vbmi"`, while 256-bit and 128-bit tests run with `enable = "avx512vbmi,avx512vl"`.

Two-source permute tests build byte vectors with alternating selectors that pull from source `a` and from source `b`, where `b` is often filled with `100`. Mask tests check zero masks against the passthrough operand or zero vector and all-one masks against the full permute result. `mask2` tests specifically verify that a zero mask returns `idx`.

One-source permute tests verify byte shuffles through `vpermb`-backed wrappers and check both merge and zero-mask behavior. Multishift tests validate `vpmultishiftqb` behavior across widths and use the same mask and zero-mask selection structure.

Codegen checks are supplied through `assert_instr` attributes for `vpermt2b`, `vpermi2b`, `vpermb`, and `vpmultishiftqb`, with the noted `vperm` placeholders on some `permutex2var` forms.
