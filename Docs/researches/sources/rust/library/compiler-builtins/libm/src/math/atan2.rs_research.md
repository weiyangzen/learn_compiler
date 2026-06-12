# Research: sources/rust/library/compiler-builtins/libm/src/math/atan2.rs

## Purpose

Implements double-precision quadrant-aware arctangent.

## Important APIs/Data Structures

`atan2(y: f64, x: f64)`, constants `PI` and `PI_LO`.

## Control Flow

Handles NaNs, x=1 fast path, signed-zero quadrants, x=0, infinities, extreme ratios, computes `atan(|y/x|)` when needed, and applies quadrant correction using sign bits.

## Dependencies

Depends on `atan` and `fabs`.

## Integration Points

Public `atan2` entry and a consumer of the `atan` kernel.

## Risks

Signed zeros, infinities, and tiny ratios with negative x are highly observable compatibility cases.

## Test/Build Signals

Local sanity test covers zeros and representative quadrants; ignored on i586 due possible rounding differences.
