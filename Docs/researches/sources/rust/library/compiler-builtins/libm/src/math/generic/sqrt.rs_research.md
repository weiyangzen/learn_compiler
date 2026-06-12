# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/sqrt.rs

## Purpose

Provides generic square root with status support.

## Important APIs/Data Structures

`sqrt_round<F>` plus Goldschmidt helper machinery

## Control Flow

handles zero, infinity, NaN, negative inputs, and subnormals; reduces to mantissa/exponent form; uses reciprocal-square-root table estimates with Goldschmidt iterations; then rounds by comparing integer square residuals

## Dependencies

Depends on `Float traits, widened integer traits, `Round`, `FpResult`, `Status`, `cold_path`, and per-type `SqrtHelper``.

## Integration Points

public `sqrt` fallbacks and hypot implementations

## Risks

table indexing, subnormal normalization, final rounding, invalid status for negatives, and f16 fenv limitations are major risks

## Test/Build Signals

test-only `SqrtHelper` export and downstream sqrt/hypot tests are the primary build/test signals
