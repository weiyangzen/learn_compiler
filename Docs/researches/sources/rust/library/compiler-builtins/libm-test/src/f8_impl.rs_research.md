# Research: sources/rust/library/compiler-builtins/libm-test/src/f8_impl.rs

## Purpose

This module implements an 8-bit IEEE-like minifloat type for exhaustive and hand-checkable float testing.

## Important APIs/Data Structures

`f8` is a transparent wrapper over `u8` implementing the crate `Float` trait. Constants define zeroes, infinities, NaNs, masks, significand/exponent widths, and `ALL`, the finite non-NaN/non-infinite value table.

## Control Flow

Trait methods expose bit conversions, NaN/infinity/sign classification, representation equality, construction from bits, absolute value, and copy sign via generic libm helpers. The large `ALL` constant enumerates all finite values from negative maximum through signed zero to positive maximum.

## Dependencies

Dependencies are `std::cmp`, formatting/operator traits, crate `Float`, and generic libm helpers for fabs/copysign.

## Integration Points

It integrates with test generators or numeric helper tests that need a tiny float domain for exhaustive coverage.

## Risks

`EPSILON`, `PI`, `NEG_PI`, and `FRAC_PI_2` are marked FIXME/incorrect, while `fma` and `normalize` are unimplemented. Code paths requiring those operations cannot use `f8` safely yet.

## Test/Build Signals

Signals are compilation of f8 consumers and any exhaustive generator tests that iterate `f8::ALL`; paths invoking unimplemented methods will panic.
