# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/frexp.rs

## Purpose

Provides generic significand/exponent decomposition.

## Important APIs/Data Structures

`frexp<F>`

## Control Flow

returns `(x, 0)` for zero, NaN, or infinity; normalizes subnormals; then forces the returned significand into `[0.5, 1)` while computing the unbiased exponent

## Dependencies

Depends on `Float normalization helpers and `CastFrom` for exponent bits`.

## Integration Points

public `frexp*` wrappers

## Risks

subnormal normalization and preserving the input sign in the significand are the sensitive points

## Test/Build Signals

wrapper compilation across float widths is the visible signal; no local tests are present in this file
