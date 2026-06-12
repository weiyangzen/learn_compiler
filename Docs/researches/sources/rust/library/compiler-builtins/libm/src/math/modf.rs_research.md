# Research: sources/rust/library/compiler-builtins/libm/src/math/modf.rs

## Purpose
Splits an f64 into fractional and integral parts.

## Important APIs/Data Structures
Public API is `modf(x: f64) -> (f64, f64)`, returning `(fractional, integral)`.

## Control Flow
The function extracts the unbiased exponent. If no fractional part exists, it returns signed zero plus the original integral value. If no integral part exists, it returns `x` and signed zero. Otherwise it masks fractional bits to form the integral part and subtracts.

## Dependencies
Uses f64 bit operations only.

## Integration Points
Exported by `mod.rs`; matches the C `modf` behavior for callers.

## Risks
NaN handling depends on exponent and mantissa checks. Signed zero preservation requires the sign-bit masks to remain exact.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
