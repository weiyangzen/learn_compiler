# Research: sources/rust/src/tools/miri/src/shims/math.rs

## Purpose
This module implements selected foreign math functions and a reusable CRC32 helper. It gives Miri deterministic-enough handling for common libm calls while preserving documented imprecision and NaN behavior.

## Important APIs/Data Structures
The public extension trait provides `emulate_foreign_item_inner` for math symbols. It supports float and double variants of cube root, hyperbolic/trigonometric functions, inverse functions, `log1p`, `expm1`, gamma/error functions, `hypot`, `atan2`, `fdim`, `ldexp`/`scalbn`, and reentrant gamma functions with sign output. `compute_crc32` implements polynomial-division CRC used by architecture intrinsics.

## Control Flow
The dispatcher groups functions by arity and precision, checks a C ABI signature, reads soft-float scalars, tries `math::fixed_float_value`, otherwise computes via host floating-point operations, applies randomized ULP error, clamps to specified ranges, adjusts NaNs, and writes the result. `lgamma*_r` additionally writes the sign pointer.

## Dependencies
The file depends on rustc ABI checking, `rustc_apfloat`, Miri math helpers (`ToHost`, `ToSoft`, random error, clamping, fixed values), and `EmulateItemResult`.

## Integration Points
The top-level foreign dispatcher calls this module before platform-specific fallback. Architecture intrinsic modules can use `compute_crc32` for hardware CRC instructions.

## Risks
Host floating-point functions are used where exact precision is not guaranteed, so outputs deliberately include small nondeterminism. Unsupported math symbols return `NotSupported`. NaN adjustment and clamping must remain aligned with the interpreter's float semantics.

## Test/Build Signals
Tests should verify supported symbol dispatch, ABI mismatch failures, deterministic fixed-value cases, NaN propagation, sign pointer writes for `lgamma*_r`, and CRC32 results for 8-, 16-, 32-, and 64-bit inputs.
