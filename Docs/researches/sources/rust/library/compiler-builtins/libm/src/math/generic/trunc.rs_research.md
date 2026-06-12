# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/trunc.rs

## Purpose

Provides generic truncation toward zero with status.

## Important APIs/Data Structures

`trunc_status<F>`

## Control Flow

uses unbiased exponent to compute a clear mask, preserves only the sign for `|x| < 1`, clears fractional significand bits otherwise, and reports inexact if any cleared bit was nonzero

## Dependencies

Depends on `Float bit traits, `FpResult`, `Status`, and integer masks`.

## Integration Points

public trunc and generic round implementations

## Risks

mask computation at exponent boundaries and signed-zero preservation are the main risks

## Test/Build Signals

covered by trunc/round consumers; no local test module appears here
