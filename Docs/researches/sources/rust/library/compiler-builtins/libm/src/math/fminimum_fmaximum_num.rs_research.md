# Research: sources/rust/library/compiler-builtins/libm/src/math/fminimum_fmaximum_num.rs

## Purpose

Defines public IEEE 754-2019 minimumNumber/maximumNumber APIs.

## Important APIs/Data Structures

`fminimum_num*` and `fmaximum_num*` wrappers for f16/f32/f64/f128.

## Control Flow

Each wrapper delegates to generic number variants that return the numeric operand when only one argument is NaN.

## Dependencies

Depends on generic `fminimum_num` and `fmaximum_num` plus test support.

## Integration Points

Public APIs for 2019 number-style min/max behavior, distinct from both legacy and NaN-propagating variants.

## Risks

Single-NaN behavior and signed-zero ordering are observable and easy to regress.

## Test/Build Signals

Local tests cover NaNs, sNaNs, signed zeros, finite ordering, and infinities.
