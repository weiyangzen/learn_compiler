# Research: sources/rust/library/compiler-builtins/libm/src/math/hypot.rs

## Purpose

Implements double-precision Euclidean distance with high-accuracy CORE-MATH-derived handling.

## Important APIs/Data Structures

`hypot(x, y)`, `cr_hypot`, `fasttwosum`, hard-case helpers `as_hypot_hard`, `as_hypot_denorm`, and overflow/flag stubs.

## Control Flow

Handles NaN/infinity per IEEE, orders magnitudes, handles zero/subnormal cases, rescales exponents, computes compensated squares with FMA, refines sqrt, and enters exact integer hard paths near rounding boundaries.

## Dependencies

Depends on `sqrt`, `Float` support import, `cold_path`, f64 FMA, and local flag stubs.

## Integration Points

Public f64 hypot entry and consumer of sqrt; paired with simpler `hypotf` and approximate hypot.

## Risks

Hard-case rounding, denormal handling, overflow signaling, and currently stubbed fenv flag helpers are sensitive.

## Test/Build Signals

No local tests; reference tests should cover infinities with NaN, signed zeros, subnormals, huge/small mixes, and hard rounding cases.
