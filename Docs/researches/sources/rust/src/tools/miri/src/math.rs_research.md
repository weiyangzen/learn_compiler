# Research: sources/rust/src/tools/miri/src/math.rs

## Purpose

`math.rs` provides scalar floating-point support shared by Miri's interpreter hooks and math intrinsics. It converts between rustc apfloat soft floats and host floats, injects configurable non-deterministic rounding error, implements fixed C-standard results and result clamping for selected math functions, provides a precise soft-float square root, and wraps host-backed unary and power operations.

## Important APIs/Data Structures

- `ToHost` and `ToSoft` convert f16/f32/f64 apfloat values to and from host `f16`, `f32`, and `f64`.
- `apply_random_float_error`, `apply_random_float_error_ulp`, and `apply_random_float_error_to_imm` perturb results according to machine float settings.
- `fixed_float_value` and `fixed_powi_value` return specified edge-case outputs for selected C math functions.
- `clamp_float_value` bounds results for functions with specified ranges.
- `sqrt` is a generic precise bit-by-bit soft-float square root; `sqrt_op` adapts it to interpreter operands.
- `HostFloatOperation`, `HostUnaryFloatOp`, and `host_unary_float_op` define host-backed transcendental operations.
- `IeeeExt` adds common constants and clamping to apfloat IEEE values.

## Control Flow

For imprecise operations, callers first try `fixed_float_value` or `fixed_powi_value`. If no fixed output applies, they compute through host floats, apply a random ULP error when enabled, clamp where the C standard guarantees a range, adjust NaNs, and write the result.

`apply_random_float_error_ulp` exits early when non-determinism is disabled, rounding errors are disabled, the value is zero, or the value is non-finite. Otherwise it chooses an error in `[-N, N]` ULPs based on `FloatRoundingErrorMode` and shifts the value. `sqrt` handles zero, NaN, negative, infinity, and normal categories separately; normal values use an integer digit-by-digit square-root algorithm and round to nearest.

## Dependencies

The file depends on rustc apfloat IEEE semantics and categories, rustc type information for float widths, `rand` through the machine RNG, interpreter immediate/scalar conversion APIs, and `FloatRoundingErrorMode` from `machine.rs`. It also uses `adjust_nan` and `generate_nan` through the interpreter context.

## Integration Points

`intrinsics/math.rs` and `intrinsics/simd.rs` call this file for scalar and SIMD math intrinsics. `machine.rs` uses `apply_random_float_error_to_imm` in the `Machine::apply_float_nondet` hook and delegates NaN behavior to `operator.rs` helper methods. The internal unit test module validates `sqrt` across half, single, double, and quad semantics.

## Risks

Host-backed functions inherit host/platform behavior for operations without guaranteed precision, although Miri intentionally adds nondeterministic error to model that. f128 host-backed operations are absent because no host type exists here. Fixed-value and clamping tables must track the C standard and common libc behavior. Random error intentionally skips zeros and non-finite values, which is a modeling choice documented in comments. The square-root algorithm is subtle and should be protected by tests across subnormal, maximal, exact, and inexact values.

## Test/Build Signals

The file contains `test_sqrt`, which exercises exact and inexact values for half/single/double/quad. Broader signals should include math intrinsic tests with float non-determinism on/off, max-error mode, NaN propagation, signaling NaN edge cases, C fixed-value cases for pow/atan2/hypot-like functions, and SIMD per-lane reuse.
