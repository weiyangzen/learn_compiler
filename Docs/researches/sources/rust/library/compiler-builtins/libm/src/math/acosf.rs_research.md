# Research: sources/rust/library/compiler-builtins/libm/src/math/acosf.rs

## Purpose

Implements single-precision arccosine using the fdlibm-derived float approximation and branch structure adapted from the double implementation.

## Important APIs/Data Structures

Constants include split pi/2 terms plus `P_S0..P_S2` and `Q_S1` for the rational correction. Helper `r(z)` evaluates the float approximation. Public `acosf(x: f32) -> f32` calls `sqrtf` and is conditionally annotated with `no_panic`.

## Control Flow

`acosf` classifies `|x| >= 1` by raw bits, returning zero for `acos(1)`, pi for `acos(-1)`, and NaN for out-of-domain/NaN inputs. For `|x| < 0.5`, tiny values return pi/2 plus a small inexactness term; other values use the rational correction. Negative large-magnitude inputs use the `pi - 2*asin(...)` transform, and positive inputs above 0.5 split the square root by masking low bits before applying the correction.

## Dependencies

The file depends on `super::sqrt::sqrtf`, raw `f32` bit manipulation, and local constants. It is re-exported by the math module and available through crate root and `Libm::<f32>::acos`.

## Integration Points

The operation metadata in `op.rs` connects this function to `acosf` tests. It shares precision policy with the `Acos` base name and participates in Musl, MPFR, random, edge, spaced, and extensive suites.

## Risks

Endpoint and NaN handling are sensitive because bit patterns determine exact branches. The square-root high-part mask `0xfffff000` is a precision device; changing it can affect final ULP error. Very tiny inputs intentionally force inexactness.

## Test/Build Signals

Expected tolerance is one ULP for `Acos`. Test signals should be strongest near `x = -1`, `x = 1`, subnormal/tiny values, and values just above or below `0.5`.
