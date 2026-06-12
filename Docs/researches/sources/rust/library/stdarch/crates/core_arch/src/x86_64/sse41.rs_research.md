# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/sse41.rs

## Purpose

`sse41.rs` implements x86_64-only SSE4.1 extraction and insertion of 64-bit lanes in `__m128i`.

## Important APIs/Data Structures

The public const APIs are `_mm_extract_epi64<const IMM1: i32>(a: __m128i) -> i64` and `_mm_insert_epi64<const IMM1: i32>(a: __m128i, i: i64) -> __m128i`. They use const generics for the lane selector.

## Control Flow

`_mm_extract_epi64` transmutes the integer vector to `[i64; 2]` and selects `IMM1 & 1`; `_mm_insert_epi64` updates that lane and transmutes back. Tests verify both lane positions.

## Dependencies

Dependencies are shared x86 vector types, `core::mem::transmute`, target feature `sse4.1`, and `stdarch_test::assert_instr` for `pextrq` and `pinsrq`.

## Integration Points

The module is re-exported from `x86_64/mod.rs` as part of stable x86 SIMD support and supplies the 64-bit lane forms missing from 32-bit x86.

## Risks

Risks include lane-index masking semantics, transmute layout assumptions for `__m128i`, and const-generic legacy argument ordering compatibility.

## Test/Build Signals

Build/test signals are const test execution, `assert_instr(pextrq/pinsrq)`, and successful use of `#[rustc_legacy_const_generics]`.
