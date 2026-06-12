# Research: sources/rust/library/compiler-builtins/libm/src/math/log10.rs

## Purpose
Implements f64 base-10 logarithm using the same core reduction as `log` with extra-precision base conversion.

## Important APIs/Data Structures
Public API is `log10(x: f64) -> f64`. Constants include split `1/ln(10)`, split `log10(2)`, and `LG1..LG7` polynomial coefficients.

## Control Flow
Handles invalid and special inputs, scales subnormals, reduces to `1+f`, computes a high/low approximation for `log(1+f)`, scales it by `1/ln(10)`, and adds `k*log10(2)` with compensated summation.

## Dependencies
No explicit imports.

## Integration Points
Exported by `mod.rs` as `log10`.

## Risks
The high/low splitting of `hi`, `lo`, `val_hi`, and `val_lo` is accuracy-critical. Bit masks must match f64 layout.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
