# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sse42.rs

## Purpose
This file implements x86 SSE4.2 intrinsics, primarily packed string comparison operations, CRC32 accumulation helpers, and signed 64-bit packed greater-than comparison.

## Important APIs/Data Structures
- `_SIDD_*` constants define string-comparison control bits: element width/signedness, comparison operation, polarity, index selection, and mask format.
- `_mm_cmpistrm`, `_mm_cmpistri`, and flag-query wrappers `_mm_cmpistrz`, `_mm_cmpistrc`, `_mm_cmpistrs`, `_mm_cmpistro`, `_mm_cmpistra` operate on implicit-length strings in two `__m128i` vectors.
- `_mm_cmpestrm`, `_mm_cmpestri`, and flag-query wrappers `_mm_cmpestrz`, `_mm_cmpestrc`, `_mm_cmpestrs`, `_mm_cmpestro`, `_mm_cmpestra` operate on explicit lengths.
- `_mm_crc32_u8`, `_mm_crc32_u16`, and `_mm_crc32_u32` expose CRC32 instruction forms for 32-bit accumulators.
- `_mm_cmpgt_epi64` returns a packed mask for signed 64-bit lane comparisons.

## Control Flow
The string functions validate `IMM8` with `static_assert_uimm_bits!(IMM8, 8)` and call LLVM intrinsics for the corresponding `pcmpistr*` or `pcmpestr*` operation. The flag-query variants select alternate LLVM return modes while sharing the same source operands and immediate control byte. CRC32 functions call width-specific LLVM intrinsics. `_mm_cmpgt_epi64` is implemented as a const SIMD comparison over `i64x2`.

## Dependencies
- Imports `crate::core_arch::{simd::*, x86::*}` and `crate::intrinsics::simd::*`.
- Uses `stdarch_test::assert_instr` in test builds.
- Relies on LLVM externs for `pcmpistri`, `pcmpistrm`, `pcmpestri`, `pcmpestrm`, and CRC32 forms.

## Integration Points
The module feeds the public x86 SSE4.2 namespace. Its `_SIDD_*` constants are intended to be OR-combined by callers and used as const-generic immediates. Tests use `#[simd_test(enable = "sse4.2")]` and shared vector assertion helpers.

## Risks
- String comparison semantics are dense: immediate bits combine signedness, aggregation mode, polarity, and output format.
- Explicit-length operations must preserve Intel-defined behavior for negative or out-of-range lengths as lowered by LLVM.
- Flag-query wrappers depend on choosing the correct LLVM intrinsic predicate result.
- CRC32 is the SSE4.2 CRC instruction polynomial behavior, not a generic software CRC32.

## Test/Build Signals
The test module covers each compare-result and flag wrapper, CRC32 width, and `_mm_cmpgt_epi64`, with `assert_instr` checks for `pcmpistrm`, `pcmpistri`, `pcmpestrm`, `pcmpestri`, `crc32`, and `pcmpgtq`. Passing tests under SSE4.2 is the primary signal; immediate validation is also checked at compile time by const-generic usage.
