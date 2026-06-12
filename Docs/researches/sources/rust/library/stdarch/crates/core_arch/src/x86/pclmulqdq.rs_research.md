# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/pclmulqdq.rs

## Purpose

This file exposes the x86 PCLMULQDQ carry-less multiplication intrinsic. It provides a Rust wrapper for multiplying selected 64-bit polynomial halves of two 128-bit integer vectors over GF(2).

## Important APIs/Data Structures

The public API is `_mm_clmulepi64_si128<const IMM8: i32>(a: __m128i, b: __m128i) -> __m128i`. The const immediate selects which 64-bit halves of `a` and `b` participate in the carry-less multiply; only bits 0 and 4 are semantically meaningful by the hardware, though the wrapper enforces an 8-bit immediate.

The private LLVM binding is `pclmulqdq(a, b, imm8)`, linked to `llvm.x86.pclmulqdq`.

## Control Flow

The wrapper validates `IMM8` with `static_assert_uimm_bits!(IMM8, 8)`, casts it to `u8`, and calls the LLVM intrinsic. There is no manual polynomial logic in production code; the test module contains reference constants.

## Dependencies

The file depends on `__m128i` from `crate::core_arch::x86`, the shared `static_assert_uimm_bits!` macro, and test-only `stdarch_test::assert_instr`/`simd_test`. Tests use helper constructors and equality checks from the x86 test surface.

## Integration Points

`x86/mod.rs` reexports this module under the stable `simd_x86` feature. The wrapper is gated with `#[target_feature(enable = "pclmulqdq")]`, and callers normally access it through `std::arch::x86` or `std::arch::x86_64`.

## Risks

The key correctness risk is preserving immediate semantics and const-generic validation. Because the intrinsic operates on bit patterns rather than signed integers, tests explicitly allow overflowing literals to avoid misleading signedness issues. Any representation change to `__m128i` would affect direct passing to LLVM.

## Test/Build Signals

The test `test_mm_clmulepi64_si128` runs under `#[simd_test(enable = "pclmulqdq")]` and checks all four useful half-selection immediates (`0x00`, `0x10`, `0x01`, `0x11`) against published constants plus an additional high-bit multiplication case. `assert_instr(pclmul, IMM8 = 0)` checks instruction selection.
