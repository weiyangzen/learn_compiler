# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/ceil.rs

## Purpose

Provides generic upward integral rounding with `FpResult` status.

## Important APIs/Data Structures

`ceil_status<F>`

## Control Flow

uses exponent inspection and significand masks to detect fractional bits, increments positive finite values before clearing them, and maps small negatives to `-0.0`

## Dependencies

Depends on `Float`, `FpResult`, integer masks, and `Status::INEXACT``.

## Integration Points

public `ceil` wrappers and arch fallback comparisons

## Risks

off-by-one masks around exponent boundaries and signed-zero handling for `-1 < x < 0`

## Test/Build Signals

wrapper tests in `math/ceil.rs` cover exact values, fractional positives/negatives, infinities, and precision-boundary powers
