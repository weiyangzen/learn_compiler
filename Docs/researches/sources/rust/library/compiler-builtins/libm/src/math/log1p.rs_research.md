# Research: sources/rust/library/compiler-builtins/libm/src/math/log1p.rs

## Purpose
Implements f64 `log(1+x)` accurately, especially for small `x`.

## Important APIs/Data Structures
Public API is `log1p(x: f64) -> f64`. Constants `LN2_HI/LO` and `LG1..LG7` match the `log` polynomial.

## Control Flow
The function handles `x <= -1`, tiny `x`, infinity/NaN, and direct small ranges where `f=x`. Otherwise it computes `u=1+x`, correction `c/u` for rounding of `u`, reduces `u`, evaluates the log polynomial, and recombines with `k*ln2 + c`.

## Dependencies
Uses the `force_eval` macro for subnormal/tiny signal behavior.

## Integration Points
Exported by `mod.rs`; used by clients needing cancellation-safe `log(1+x)`.

## Risks
The correction term `c` is essential when `1+x` rounds. Boundary constants around `sqrt(2)` and `-1` are sensitive.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` applies.
