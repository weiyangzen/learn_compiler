# Research: sources/rust/library/compiler-builtins/libm/src/math/fminimum_fmaximum.rs

## Purpose

Defines public IEEE 754-2019 minimum/maximum APIs that propagate NaN.

## Important APIs/Data Structures

`fminimum*` and `fmaximum*` wrappers for f16/f32/f64/f128.

## Control Flow

Each wrapper delegates directly to `generic::fminimum` or `generic::fmaximum`.

## Dependencies

Depends on generic 2019 minimum/maximum implementations and test support.

## Integration Points

Public APIs for strict NaN-propagating minimum/maximum behavior.

## Risks

Must not be confused with legacy `fmin/fmax` or number variants; signed-zero ordering is specified.

## Test/Build Signals

Local tests cover NaN propagation, signed-zero ordering, finite ordering, and infinities.
