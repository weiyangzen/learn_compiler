# Research: sources/rust/library/compiler-builtins/libm-test/src/mpfloat.rs

## Purpose

Provides MPFR-backed reference implementations for libm and compiler-builtins operations when the `build-mpfr` feature is enabled. It lets tests compare crate results against high-precision or exact integer behavior through the same `MathOp` abstraction used elsewhere.

## Important APIs/Data Structures

`MpOp` extends `MathOp` with reusable `MpTy`, `new_mp()`, and `run()`. `new_mpfloat<F>` allocates a `rug::Float` with the target float significand precision. `prep_retval` subnormalizes and rounds a `MpFloat` before converting back. Macro families implement common unary, binary, and ternary float operations, operations without rounding helpers, extend/truncate conversions, float/int conversions, and integer operations. Manual implementations handle special functions such as lgamma variants and nextafter variants.

## Control Flow

A test creates `Op::new_mp()` once, then calls `Op::run(&mut state, input)` for each generated case. The implementation assigns concrete inputs into cached `rug::Float` or `rug::Integer` storage, performs the MPFR/rug operation with nearest rounding where applicable, subnormalizes if returning a float, then converts to the associated Rust return type. Unsupported or special cases are skipped by macro configuration and implemented manually if needed.

## Dependencies

The file depends on `rug` float/integer APIs and conversion traits from `rug::az`. It uses listed abstractions `MathOp`, `Arg0`, `Arg1`, `Arg2`, `Ret0`, `Ret1`, and `Float`. The operation list and metadata come from `libm_macros::for_each_function!` and `crate::op` modules.

## Integration Points

This is the basis for `tests/multiprecision.rs`, `tests/z_extensive/run.rs`, and `tests/u256.rs` where MPFR/GMP behavior is the oracle. It integrates with `precision.rs` because MPFR NaN behavior and known disagreement cases require validation overrides.

## Risks

MPFR can be infeasible for very large Bessel inputs and does not preserve all NaN payload semantics, so some operations require skips or special validation. The macro skip list is large and must stay synchronized with operation coverage; missing an implementation becomes a compile-time failure for MPFR tests.

## Test/Build Signals

Feature gating is the main build signal: this file is only public when `build-mpfr` is enabled. Runtime signals are MPFR comparison failures, extensive test failures, and panics from MPFR assertions for ignored infeasible cases.
