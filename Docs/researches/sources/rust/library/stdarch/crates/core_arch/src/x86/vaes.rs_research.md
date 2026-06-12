# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/vaes.rs

## Purpose
This file implements Vector AES (VAES) intrinsics for 256-bit and 512-bit vectors, applying AES encrypt/decrypt round operations independently across 128-bit lanes.

## Important APIs/Data Structures
- `_mm256_aesenc_epi128`, `_mm256_aesenclast_epi128`, `_mm256_aesdec_epi128`, and `_mm256_aesdeclast_epi128` operate on `__m256i`.
- `_mm512_aesenc_epi128`, `_mm512_aesenclast_epi128`, `_mm512_aesdec_epi128`, and `_mm512_aesdeclast_epi128` operate on `__m512i`.
- LLVM externs map to `llvm.x86.aesni.aesenc.*`, `aesenclast.*`, `aesdec.*`, and `aesdeclast.*` for 256/512 widths.

## Control Flow
Each public wrapper is a direct `#[target_feature]`-gated call to the width-specific LLVM intrinsic. The 256-bit forms require `vaes`; the 512-bit forms require `vaes,avx512f`. Tests decompose wide vectors into 128-bit lanes and compare vectorized results against scalar AES-NI operations.

## Dependencies
- Imports `__m256i` and `__m512i` from `crate::core_arch::x86`.
- Test code depends on AVX/AVX2/AVX512 extraction and broadcast helpers plus AES-NI linear intrinsics from the x86 namespace.
- Uses `stdarch_test::assert_instr` for opcode checks.

## Integration Points
The module contributes VAES APIs to the x86 intrinsic namespace. It integrates with existing AES-NI semantics by verifying each 128-bit lane against the corresponding scalar AES operation.

## Risks
- VAES operates per 128-bit lane; cross-lane assumptions would be incorrect.
- 512-bit functions require both VAES and AVX512F in this implementation.
- Test constants are bit patterns stored in signed vector types, so overflow lint handling must remain in place.

## Test/Build Signals
Tests use `#[simd_test]` with VAES feature combinations and compare 256/512-bit results against AES-NI lane-wise reference results. `assert_instr` expects `vaesenc`, `vaesenclast`, `vaesdec`, and `vaesdeclast`.
