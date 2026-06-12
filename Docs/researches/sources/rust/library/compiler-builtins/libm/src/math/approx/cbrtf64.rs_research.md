# Research: sources/rust/library/compiler-builtins/libm/src/math/approx/cbrtf64.rs

## Purpose

Provides a compact approximate `f64` cube-root routine, ported from the classic Sun/FreeBSD algorithm and exported by the approximate math module.

## Important APIs/Data Structures

`cbrtf64(x: f64) -> f64`; constants `B1`, `B2`, and polynomial coefficients `P0..P4` encode the initial exponent estimate and reciprocal cube-root approximation.

## Control Flow

The function handles NaN/infinity and zero/subnormal cases, builds a rough cube-root from exponent bits, refines it with a polynomial, rounds the intermediate away from zero to 23 bits, then performs one Newton step to near-full precision.

## Dependencies

`core::f64`, raw IEEE-754 bit manipulation, and no sibling source beyond the approximate module re-export.

## Integration Points

Re-exported from `approx/mod.rs`; likely used where smaller or faster approximations are acceptable.

## Risks

Accuracy is intentionally lower than the main `cbrt`; subnormal scaling and sign-bit reconstruction are sensitive to bit constants.

## Test/Build Signals

Build signal is successful no-panic/portable compilation; there is no local test module, so compare behavior against the main `cbrt` or reference vectors if changed.
