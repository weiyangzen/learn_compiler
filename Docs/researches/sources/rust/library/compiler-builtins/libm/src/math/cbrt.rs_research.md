# Research: sources/rust/library/compiler-builtins/libm/src/math/cbrt.rs

## Purpose

Implements correctly rounded or near-correct double-precision cube root with explicit rounding support.

## Important APIs/Data Structures

`cbrt(x)`, `cbrt_round(x, Round) -> FpResult<f64>`, coefficient arrays `ESCALE`, `C`, and hard-case tables.

## Control Flow

Handles zero/inf/NaN/subnormal cases, normalizes exponent modulo 3, approximates cube root on [1,2), applies Newton-like corrections using FMA, checks near-rounding hard cases, adjusts directed rounding, and reconstructs the final exponent.

## Dependencies

Depends on `Float`, `FpResult`, `Round`, `cold_path`, `fma`, and hex float macros.

## Integration Points

Public f64 `cbrt`; separate from approximate `cbrtf64` and f32 `cbrtf`.

## Risks

Hard-case constants, directed-rounding paths, subnormal normalization, and x87 FMA behavior are very sensitive.

## Test/Build Signals

Local spot check covers a known f64 bit result, skipped on x86_no_sse2 due inaccurate FMA.
