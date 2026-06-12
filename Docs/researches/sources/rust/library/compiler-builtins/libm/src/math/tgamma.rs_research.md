# Research: sources/rust/library/compiler-builtins/libm/src/math/tgamma.rs

## Purpose
This file implements the `f64` Gamma function using a Lanczos approximation for positive inputs and the reflection formula for negative non-integers.

## Important APIs/Data Structures
The public API is `pub fn tgamma(mut x: f64) -> f64`. Internal helpers include `sinpi` for `sin(pi*x)` reduction and `s` for the Lanczos rational function. Constants include `PI`, `GMHALF`, coefficient arrays `SNUM`/`SDEN`, and small factorial table `FACT`.

## Control Flow
Special cases handle NaN/infinity, tiny values as `1/x`, integer poles/factorials, and overflow/underflow extremes. For the main path, the function computes `absx + g - 0.5`, compensates addition error, evaluates `s(absx) * exp(-y)`, applies reflection for negative inputs, adjusts for error, then multiplies by `pow(y, 0.5*z)^2`.

## Dependencies
It depends on sibling `exp`, `floor`, `k_cos`, `k_sin`, and `pow`, plus `crate::support::unchecked_div_isize` and `force_eval!`.

## Integration Points
`tgammaf` delegates through this implementation and casts to `f32`. The trigonometric kernels are used indirectly for reflection.

## Risks
Gamma has poles, huge dynamic range, and sign-sensitive underflow near negative inputs. The unchecked division in `sinpi` depends on a nonzero divisor and constrained `n`. Coefficients and thresholds are precision-critical.

## Test/Build Signals
No local tests are present. Validation should include poles at nonpositive integers, small factorials, reflection signs, overflow around large positives, and underflow for large negative inputs.
