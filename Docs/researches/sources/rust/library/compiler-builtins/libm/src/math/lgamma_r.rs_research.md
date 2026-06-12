# Research: sources/rust/library/compiler-builtins/libm/src/math/lgamma_r.rs

## Purpose
Implements f64 reentrant log-gamma, returning both `log(|Gamma(x)|)` and the sign of `Gamma(x)`.

## Important APIs/Data Structures
Public API is `lgamma_r(x: f64) -> (f64, i32)`. Private `sin_pi` supports the reflection formula. Coefficient groups `A/T/U/V/S/R/W` implement interval-specific approximations.

## Control Flow
The function handles NaN/inf, tiny values, and negative reflection first. Positive inputs are split into ranges: near 1/2 with local polynomials, `[2,8)` with recurrence products, `[8,2^58)` with Stirling expansion, and huge values with `x*(log(x)-1)`.

## Dependencies
Uses `floor`, `k_cos`, `k_sin`, `log`, and `unchecked_div_i32`.

## Integration Points
Used by `lgamma.rs`; exported by `mod.rs`.

## Risks
Reflection near negative integers is delicate because `sin(pi*x)` controls sign and pole detection. The comment notes C99-compatible behavior for `-inf`.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
