# Research: sources/rust/library/compiler-builtins/libm-test/tests/multiprecision.rs

## Purpose

Runs generated tests against MPFR-backed reference operations, treating multiprecision behavior as the high-accuracy basis.

## Important APIs/Data Structures

`BASIS` is `CheckBasis::Mpfr`. `mp_runner<Op>` owns reusable MPFR state from `Op::new_mp()`, computes the reference with `Op::run`, calls the crate routine, and validates. The `mp_tests!` macro emits case-list, random, edge-case, and quickspace tests for each operation.

## Control Flow

The macro-generated tests construct `CheckCtx` values with `GeneratorKind::List`, `Random`, `EdgeCases`, or `Spaced`, obtain inputs from the matching generator, and pass them through `mp_runner`. The function list skips nextafter variants pending test work and marks Bessel integer-order variants ignored because very large values are infeasible or can assert inside MPFR.

## Dependencies

The file depends on the `build-mpfr` feature, `libm_test::mpfloat::MpOp`, generator modules, generic call/validation traits, and `libm_macros` for operation enumeration.

## Integration Points

This is the main correctness oracle for libm and compiler-builtins operations. It drives `precision.rs` expected tolerances and is the non-extensive counterpart to `tests/z_extensive/run.rs`.

## Risks

MPFR does not mirror every libm semantic exactly, especially NaN payloads and some sign conventions, so overrides are needed. Tests can be expensive if iteration policies are too high. Missing `MpOp` implementations become compile-time failures.

## Test/Build Signals

Signals include feature-gated compilation, ignored markers for infeasible functions, MPFR comparison failures with detailed context, and generator count/log output.
