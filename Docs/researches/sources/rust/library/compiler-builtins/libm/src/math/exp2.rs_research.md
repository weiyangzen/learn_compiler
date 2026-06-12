# Research: sources/rust/library/compiler-builtins/libm/src/math/exp2.rs

## Purpose

Implements double-precision base-2 exponential with a large lookup table.

## Important APIs/Data Structures

`exp2(x: f64)` and table `TBL` of exp2 entries plus correction terms.

## Control Flow

The algorithm filters exceptional cases, reduces x into table index plus small residual, evaluates a polynomial around the residual, and scales the result by a power of two.

## Dependencies

Depends on `scalbn` and i586 `x87_exp2` dispatch; table data is local.

## Integration Points

Public f64 exp2 entry and dependency of exp10.

## Risks

Large table indexing, overflow/underflow thresholds, and residual polynomial constants determine ulp behavior.

## Test/Build Signals

Build plus reference tests for small, integer, fractional, threshold, infinity, and NaN inputs are the signals.
