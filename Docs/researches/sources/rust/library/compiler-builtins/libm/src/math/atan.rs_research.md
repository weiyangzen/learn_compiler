# Research: sources/rust/library/compiler-builtins/libm/src/math/atan.rs

## Purpose

Implements double-precision arctangent with range reduction and polynomial approximation.

## Important APIs/Data Structures

`atan(x: f64)`, tables `ATANHI`, `ATANLO`, and `AT`.

## Control Flow

Handles huge/NaN/tiny inputs, maps magnitude to one of four reduced intervals, evaluates split odd/even polynomial terms, adds the appropriate atan table correction, and restores sign.

## Dependencies

Depends on `fabs`, `force_eval!`, and table indexing macro `i!`.

## Integration Points

Used directly as public atan and internally by `atan2`.

## Risks

Interval thresholds, table split constants, and x87 tiny/underflow effects are sensitive.

## Test/Build Signals

Local tests cover common angles, zero, infinities, and NaN.
