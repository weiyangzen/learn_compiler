# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/floor.rs

## Purpose

Provides generic downward integral rounding with status.

## Important APIs/Data Structures

`floor_status<F>`

## Control Flow

detects exact integers by exponent/mask, decrements negative finite values before clearing fractional bits, and maps small positives to `+0.0` and small negatives to `-1.0`

## Dependencies

Depends on `Float`, `FpResult`, integer masks, and `Status::INEXACT``.

## Integration Points

public `floor` wrappers and i586 required arch path

## Risks

signed-zero and `-1 < x < 0` behavior are easy to regress; mask construction must be correct at significand-width boundaries

## Test/Build Signals

wrapper tests in `math/floor.rs` cover fractional cases, infinities, and precision-boundary powers
