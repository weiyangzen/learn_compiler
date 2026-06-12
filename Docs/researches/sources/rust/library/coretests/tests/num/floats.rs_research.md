# Research: sources/rust/library/coretests/tests/num/floats.rs

## Purpose
This file is the broad coretests suite for primitive floating-point APIs across `f16`, `f32`, `f64`, and `f128`. It validates classification, special values, bit-preserving behavior, ordering, arithmetic helpers, rounding, transcendental functions, conversion APIs, and constants in both runtime and const contexts where supported.

## Important APIs and Data Structures
The central abstraction is the local `TestableFloat` trait. It supplies per-type bit widths, integer bit carriers, tolerances, canonical raw bit patterns, NaN payload masks, extrema, expected `mul_add` results, and platform-specific tolerance overrides.

The `float_test!` macro expands each logical test into per-float-type modules and, by default, duplicate `const` tests. Per-type attributes allow tests to be gated by `target_has_reliable_f16`, `target_has_reliable_f16_math`, `target_has_reliable_f128`, `target_has_reliable_f128_math`, `miri`, and platform-specific ignores.

The `assert_approx_eq!` macro compares numeric results with a type-specific tolerance. The `assert_biteq!` macro compares `to_bits()` output so signed zeroes and NaN payloads are checked exactly.

## Control Flow
The file first defines type metadata and helpers, then repeatedly invokes `float_test!` for each API area. Each invocation emits `test_f16`, `test_f32`, `test_f64`, and `test_f128` functions, plus corresponding `const_` tests unless disabled.

The logical test groups cover arithmetic operator trait methods, `%`, NaN/infinity/zero classification, `min`/`max` and IEEE-style `minimum`/`maximum`, `midpoint`, `abs`, `copysign`, Euclidean division/remainder, rounding functions, fractional decomposition, sign tests, `next_up`/`next_down`, `sqrt` domain behavior, `clamp` panic paths, total ordering including signaling NaNs, reciprocals, powers, exponentials, logarithms, inverse hyperbolic functions, gamma/ln-gamma, degree/radian conversion, algebraic operations, bit conversions, `mul_add`, integer `From` conversions, exact integer constants, and real constants.

## Dependencies
The tests use `std::hint::black_box` to keep NaN min/max cases from being optimized into a weaker path, `std::num::FpCategory` for classification, and `std::ops::{Add, Div, Mul, Rem, Sub}` for trait-method equivalence checks. They depend on core primitive float inherent methods and constants, including unstable or target-gated `f16`/`f128` behavior.

## Integration Points
The module exports `assert_biteq` and `float_test` for sibling numeric tests. It is included by the numeric coretests module and exercises the public primitive float API surface implemented in `core`.

## Risks
Several assertions are sensitive to platform math library behavior, target float support, and Miri softfloat precision. The file deliberately uses relaxed tolerances for Miri, `f16`, and i586 without SSE2. NaN signaling behavior and min/max lowering have known backend hazards, reflected by conditional checks and FIXME comments.

## Test/Build Signals
Successful execution means primitive float APIs match expected runtime and const behavior for the enabled target types. Disabled or ignored paths indicate unsupported target math, excessive Miri cost, or known platform library issues rather than inactive coverage.
