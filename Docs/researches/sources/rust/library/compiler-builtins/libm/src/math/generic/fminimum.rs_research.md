# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fminimum.rs

## Purpose

Provides IEEE 754-2019 minimum that propagates NaN.

## Important APIs/Data Structures

`fminimum<F>`

## Control Flow

returns a NaN operand if present, otherwise orders numbers and prefers `-0.0` when the inputs are opposite signed zeros

## Dependencies

Depends on `Float comparison, `biteq`, sign checks, and canonicalization`.

## Integration Points

public `fminimum*` wrappers

## Risks

signed-zero ordering and NaN propagation distinguish this from `fmin` and `fminimum_num`

## Test/Build Signals

wrapper tests in `math/fminimum_fmaximum.rs` cover zero ordering, NaN propagation, and finite/infinite pairs
