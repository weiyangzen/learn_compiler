# Research: sources/rust/library/compiler-builtins/libm/src/math/sqrt.rs

## Purpose
Implements square root APIs for supported float widths.

## Important APIs/Data Structures
Public APIs include `sqrtf`, `sqrt`, and cfg-gated `sqrtf16`/`sqrtf128`. They call `generic::sqrt_round(x, Round::Nearest).val` when no architecture implementation is selected.

## Control Flow
Each function first allows `select_implementation!` to use architecture intrinsics for supported targets, then falls back to generic nearest-rounding sqrt.

## Dependencies
Uses `super::generic` and `crate::support::Round`; tests use `SqrtHelper`, `Float`, `FpResult`, `HInt`, and `Status`.

## Integration Points
Exported by `mod.rs`; used by Bessel and power functions.

## Risks
Architecture paths must match generic IEEE behavior exactly, including invalid status for negative finite inputs and signed zero preservation.

## Test/Build Signals
Inline tests cover sanity, IEEE special behavior, and bit-pattern conformance for f16/f32/f64/f128 where enabled.
