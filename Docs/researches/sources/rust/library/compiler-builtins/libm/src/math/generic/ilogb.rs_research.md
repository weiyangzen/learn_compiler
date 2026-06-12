# Research: sources/rust/library/compiler-builtins/libm/src/math/generic/ilogb.rs

## Purpose

Provides generic integer binary exponent extraction.

## Important APIs/Data Structures

`ilogb<F>`

## Control Flow

returns exponent bits for normals, scans subnormal leading bits, and uses sentinel values plus forced invalid evaluation for zero, NaN, and infinity

## Dependencies

Depends on `Float bit traits, `MinInt`, and `force_eval!``.

## Integration Points

public `ilogb*` wrappers

## Risks

C-compatible sentinels (`i32::MIN`, `i32::MAX`) and invalid-exception side effects must match expectations

## Test/Build Signals

build coverage comes through public wrappers; no local test module appears here
