# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/aes.rs

## Purpose

This file implements the x86 AES-NI intrinsic wrappers corresponding to the C `wmmintrin.h` AES operations. It provides AES encryption round, decryption round, final round, inverse-mix-columns, and key-generation-assist APIs over the x86 `__m128i` vector type.

## Important APIs/Data Structures

- The central data type is `crate::core_arch::x86::__m128i`, used for AES state vectors and round keys.
- LLVM externs map directly to AES-NI operations:
  - `llvm.x86.aesni.aesdec`
  - `llvm.x86.aesni.aesdeclast`
  - `llvm.x86.aesni.aesenc`
  - `llvm.x86.aesni.aesenclast`
  - `llvm.x86.aesni.aesimc`
  - `llvm.x86.aesni.aeskeygenassist`
- Public wrappers:
  - `_mm_aesdec_si128(a, round_key)`
  - `_mm_aesdeclast_si128(a, round_key)`
  - `_mm_aesenc_si128(a, round_key)`
  - `_mm_aesenclast_si128(a, round_key)`
  - `_mm_aesimc_si128(a)`
  - `_mm_aeskeygenassist_si128<const IMM8: i32>(a)`

## Control Flow

Each round or transform wrapper is a single call to the matching LLVM AES intrinsic inside an unsafe block. All public functions are `#[inline]`, stable under `simd_x86`, and gated with `#[target_feature(enable = "aes")]`.

The key-generation helper adds const-generic immediate handling:

1. `#[rustc_legacy_const_generics(1)]` preserves the legacy intrinsic call shape.
2. `static_assert_uimm_bits!(IMM8, 8)` enforces that the immediate fits in 8 bits.
3. The immediate is cast to `u8` and passed to `aeskeygenassist`.

## Dependencies

- Imports `__m128i` from the x86 core architecture module.
- Depends on LLVM AES-NI intrinsic symbols for code generation.
- Test-only dependency on `stdarch_test::assert_instr` and `stdarch_test::simd_test`.
- Tests use helper APIs from `crate::core_arch::x86::*`, including `_mm_set_epi64x` and `assert_eq_m128i`.
- `static_assert_uimm_bits!` is required for compile-time immediate validation.

## Integration Points

- These wrappers are the Rust x86 AES-NI API consumed through `core::arch::x86`.
- `#[target_feature(enable = "aes")]` integrates with CPU feature detection and codegen.
- `#[cfg_attr(test, assert_instr(...))]` ties each wrapper to the expected AES assembly mnemonic.
- The immediate const generic for `_mm_aeskeygenassist_si128` must match x86 instruction encoding constraints.
- The test constants are treated as bit patterns in `__m128i`, not as signed integer values.

## Risks

- All public functions require AES CPU support. Calling them on unsupported hardware without appropriate gating is unsafe at execution time.
- AES round intrinsics are low-level building blocks; callers must provide the correct AES round structure and round keys.
- `_mm_aeskeygenassist_si128` depends on compile-time immediate validation; weakening that check would allow invalid instruction encodings.
- Correctness is tightly coupled to LLVM intrinsic behavior and to the byte/lane interpretation of `__m128i`.
- The local tests use fixed vectors and do not validate full AES encryption/decryption workflows.

## Test/Build Signals

- Each public wrapper has a `#[simd_test(enable = "aes")]` test using fixed expected vectors.
- Instruction assertions check `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`.
- `test_mm_aeskeygenassist_si128` specifically exercises an immediate value of 5, while the instruction assertion uses immediate metadata for test-time codegen matching.
- Build failures are likely to indicate missing AES target support in the test environment, LLVM intrinsic name issues, immediate validation problems, or `__m128i` helper changes.
