# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_pow.rs

## Purpose

This Criterion benchmark validates and times floating-point integer-power intrinsics.

## Important APIs/Data Structures

The file uses `float_bench!` for `powi_f32`, `powi_f64`, and cfg-gated `powi_f128`. Compiler-builtins functions come from `compiler_builtins::float::pow`: `__powisf2`, `__powidf2`, and `__powitf2` or PowerPC `__powikf2`.

## Control Flow

The f32 and f64 benches are always generated and run. f128 is only compiled and run when both `f128_enabled` and `not(no_sys_f128)` are true, because the comment notes dependence on distributed f128 multiply/divide symbols. The shared macro checks correctness before benchmarking.

## Dependencies

Dependencies are Criterion, `builtins_test::float_bench`, `compiler_builtins::float::pow`, system powi symbols, and cfgs emitted by the build script. There is no inline assembly implementation in this file.

## Integration Points

It is registered as `float_pow` requiring the `walltime` feature. It depends on the same `TestIO` mixed float/integer input generation used by the benchmark macro for `(float, i32)` signatures.

## Risks

Power functions combine repeated multiplication/division behavior, so they inherit rounding and edge-case risks from lower-level float operations. The f128 benchmark is deliberately narrower because system f128 availability is fragile.

## Test/Build Signals

Passing macro-generated assertions signal agreement with system symbols for generated bases/exponents. f128 absence on a platform may be expected if cfgs exclude it.
