# Research: sources/rust/library/compiler-builtins/builtins-test/tests/misc.rs

## Purpose
This file tests miscellaneous integer helper intrinsics and documents the deterministic fuzzer sequence.

## Important APIs/Data Structures
Tests cover `fuzz_values`, leading-zero intrinsics (`__clzsi2`, `__clzdi2`, `__clzti2`, `leading_zeros_default`, `leading_zeros_riscv`), trailing-zero intrinsics (`__ctz*`, `trailing_zeros`), and byte-swap intrinsics (`__bswap*`).

## Control Flow
`fuzz_values` asserts the first 47 `u16` values emitted by `fuzz(10, ...)`, locking down edge-case order and RNG behavior. Leading/trailing zero tests skip zero because intrinsic results are undefined for that input. Byte-swap tests use fuzzed inputs plus fixed known constants.

## Dependencies
It depends on `builtins_test::*` and `compiler_builtins::int::{leading_zeros, trailing_zeros, bswap}`.

## Integration Points
The file validates helper routines used by broader integer arithmetic implementations and target-specific alternatives such as RISC-V leading-zero logic not necessarily exercised by CI hardware.

## Risks
Changing the shared fuzzer output requires updating `fuzz_values`; otherwise unrelated harness changes fail here. Zero handling must stay skipped for clz/ctz because asserting any value would over-specify undefined intrinsic behavior.

## Test/Build Signals
Included in standard `builtins-test` runs. It is a good early signal for accidental fuzzer or bit-manipulation regressions.
