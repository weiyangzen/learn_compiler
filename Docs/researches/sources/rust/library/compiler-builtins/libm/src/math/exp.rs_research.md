# Research: sources/rust/library/compiler-builtins/libm/src/math/exp.rs

## Purpose

Implements double-precision natural exponential.

## Important APIs/Data Structures

`exp(x: f64)` with constants for ln2 splitting, inverse ln2, and polynomial coefficients `P1..P5`.

## Control Flow

Handles overflow/underflow/NaN, reduces x to `k*ln2 + r`, evaluates a rational-style polynomial on the primary range, then scales by `scalbn`.

## Dependencies

Depends on `scalbn`, `select_implementation!`, and the i586 x87 required path.

## Integration Points

Public f64 exp; used by cosh, erf, expo2, and other functions.

## Risks

Threshold constants, inexact/underflow forcing, and x87 dispatch affect correctness across targets.

## Test/Build Signals

Build plus reference tests around thresholds, tiny inputs, infinities, and NaNs are required; no local tests here.
