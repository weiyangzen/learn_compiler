# Research: sources/rust/library/compiler-builtins/libm/src/math/acos.rs

## Purpose

Implements double-precision arccosine using a FreeBSD/Sun fdlibm-derived rational approximation and argument-specific transformations.

## Important APIs/Data Structures

Constants include split pi/2 terms and polynomial/rational coefficients `PS0..PS5` and `QS1..QS4`. Helper `r(z)` evaluates the approximation ratio. Public `acos(x: f64) -> f64` is marked with `no_panic` when configured and calls `sqrt` from the math module.

## Control Flow

`acos` first inspects high/low bits to classify `|x| >= 1`, exact `1`, exact `-1`, NaN, and out-of-domain values. For `|x| < 0.5`, very tiny inputs return pi/2 with a tiny adjustment, otherwise it evaluates `pi/2 - asin` style correction. For `x < -0.5`, it computes `pi - 2*asin(sqrt((1+ x)/2))`. For `x > 0.5`, it computes `2*asin(sqrt((1-x)/2))` with a split high part of the square root and correction term.

## Dependencies

The function depends on `super::sqrt` and local constants. It uses raw `f64` bit operations to preserve fdlibm classification and precision behavior. It is re-exported through the math module and crate root.

## Integration Points

This implementation is tested through `op.rs` as the `acos` routine and through `Libm::<f64>::acos`. It is covered by Musl, MPFR, edge-case, random, spaced, and extensive tests when selected.

## Risks

Numerical risk is concentrated around domain endpoints, tiny inputs, NaNs, and the split-square-root correction for `x > 0.5`. Bit masking must remain exact; small changes to constants or branch thresholds can alter ULP behavior.

## Test/Build Signals

Expected tolerance in `precision.rs` is one ULP for `BaseName::Acos`. Build signals include `assert_no_panic` compatibility. Runtime failures should be inspected against edge cases near `-1`, `1`, `0`, NaNs, and infinities.
