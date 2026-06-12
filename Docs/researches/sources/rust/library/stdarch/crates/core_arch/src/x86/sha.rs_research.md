# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sha.rs

## Purpose

This file exposes x86 cryptographic hash and block-cipher helper intrinsics for SHA-1, SHA-256, SHA-512, SM3, and SM4 instruction families. It maps Intel-style public APIs onto LLVM x86 intrinsics while preserving Rust vector wrapper types.

## Important APIs/Data Structures

The SHA APIs include `_mm_sha1msg1_epu32`, `_mm_sha1msg2_epu32`, `_mm_sha1nexte_epu32`, `_mm_sha1rnds4_epu32`, `_mm_sha256msg1_epu32`, `_mm_sha256msg2_epu32`, and `_mm_sha256rnds2_epu32`. SHA-512 APIs are `_mm256_sha512msg1_epi64`, `_mm256_sha512msg2_epi64`, and `_mm256_sha512rnds2_epi64`.

SM3 APIs are `_mm_sm3msg1_epi32`, `_mm_sm3msg2_epi32`, and `_mm_sm3rnds2_epi32`. SM4 APIs are `_mm_sm4key4_epi32`, `_mm256_sm4key4_epi32`, `_mm_sm4rnds4_epi32`, and `_mm256_sm4rnds4_epi32`. The wrappers convert `__m128i`/`__m256i` into internal SIMD vectors such as `i32x4`, `i32x8`, `i64x2`, and `i64x4`.

## Control Flow

Each wrapper is a direct adapter: convert public vectors with `as_i32x*` or `as_i64x*`, call the matching LLVM intrinsic, then `transmute` the result back to `__m128i` or `__m256i`. Immediate-taking functions validate constants before the call: SHA-1 rounds require a 2-bit `FUNC`, while SM3 rounds require an even value in `0..=62` by checking `IMM8 == (IMM8 & 0x3e)`.

## Dependencies

The file depends on `crate::core_arch::{simd::*, x86::*}` for vector wrappers and SIMD lane types, `crate::mem::transmute` through module scope, LLVM intrinsic declarations, and shared compile-time assertion macros. Test code uses `black_box`, `stdarch_test::simd_test`, and x86 helper constructors/equality assertions.

## Integration Points

`x86/mod.rs` reexports this module under the stable `simd_x86` surface for older SHA intrinsics and the stable `sha512_sm_x86` feature for SHA-512/SM3/SM4 additions. Target features are split by family: SHA-1/SHA-256 use `sha`, SHA-512 uses `sha512,avx`, SM3 uses `sm3,avx`, and SM4 uses `sm4,avx`.

## Risks

Correctness depends on exact lane interpretation and immediate validation. Cryptographic helper instructions are typically used as components of larger algorithms, so parameter order and state layout must match Intel's specification. SHA-512 and SM3/SM4 wrappers require AVX in addition to their named crypto feature. `transmute` is representation-sensitive but consistent with the vector types from `mod.rs`.

## Test/Build Signals

The test module contains feature-gated known-vector tests for each public wrapper family: SHA-1 and SHA-256 under `sha`, SHA-512 under `sha512,avx`, SM3 under `sm3,avx`, and SM4 under `sm4,avx`. `assert_instr` attributes check expected instruction mnemonics, including immediate operands for `_mm_sha1rnds4_epu32` and `_mm_sm3rnds2_epi32`.
