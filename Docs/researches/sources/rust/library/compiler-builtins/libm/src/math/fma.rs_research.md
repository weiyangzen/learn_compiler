# Research: sources/rust/library/compiler-builtins/libm/src/math/fma.rs

## Purpose

Defines public fused multiply-add APIs and selects hardware or generic implementations.

## Important APIs/Data Structures

`fmaf`, `fma`, conditional `fmaf16` placeholder, and `fmaf128`.

## Control Flow

Public functions try arch implementations for aarch64 NEON or x86 SSE2 paths, then fall back to generic round-to-nearest algorithms.

## Dependencies

Depends on `generic`, `Round`, and `select_implementation!` arch dispatch.

## Integration Points

Public libm FMA entry and integration point for arch FMA modules.

## Risks

Correct one-rounding behavior, placeholder f16 availability, and architecture fallback consistency are important.

## Test/Build Signals

Local tests cover IEEE zero sign, f64 underflow cases, issue 263, historical segfaults, and other regressions.
