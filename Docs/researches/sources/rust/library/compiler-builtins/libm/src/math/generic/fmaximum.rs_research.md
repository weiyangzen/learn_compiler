# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/fmaximum.rs

## Purpose

Provides IEEE 754-2019 maximum that propagates NaN.

## Important APIs/Data Structures

`fmaximum<F>`

## Control Flow

returns a NaN operand if present, otherwise orders numbers and prefers `+0.0` when both operands are zero with opposite signs

## Dependencies

Depends on `Float comparison, `biteq`, sign checks, and canonicalization`.

## Integration Points

public `fmaximum*` wrappers

## Risks

signed-zero ordering and qNaN canonicalization are the primary compatibility risks

## Test/Build Signals

wrapper tests in `math/fminimum_fmaximum.rs` cover zero ordering, NaN propagation, and finite/infinite pairs
