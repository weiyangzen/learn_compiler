# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/sse42.rs

## Purpose

`sse42.rs` provides the x86_64 SSE4.2 CRC32 intrinsic for 64-bit operands.

## Important APIs/Data Structures

The public API is `_mm_crc32_u64(crc: u64, v: u64) -> u64`, which calls the LLVM extern `llvm.x86.sse42.crc32.64.64`.

## Control Flow

Control flow is a direct target-feature-gated call under `sse4.2`. The test computes a CRC update from zero and compares a fixed expected value.

## Dependencies

Dependencies are the LLVM CRC32 intrinsic, target feature `sse4.2`, and `stdarch_test::assert_instr(crc32)`.

## Integration Points

The file is re-exported from `x86_64/mod.rs` and complements smaller CRC32 forms from shared x86 modules.

## Risks

Risks are mostly signature and instruction-selection drift; CRC32 is not a cryptographic hash, but the wrapper intentionally mirrors the hardware instruction semantics.

## Test/Build Signals

Build/test signals are `assert_instr(crc32)` and a `simd_test(enable = "sse4.2")` functional case.
