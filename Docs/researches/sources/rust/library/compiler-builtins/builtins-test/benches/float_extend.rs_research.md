# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_extend.rs

## Purpose

This Criterion benchmark validates and times float widening conversions, including f16-to-f32/f64/f128 and f32/f64-to-f128 where supported.

## Important APIs/Data Structures

The file uses `float_bench!` for `extend_f16_f32`, `extend_f16_f64`, `extend_f16_f128`, `extend_f32_f64`, `extend_f32_f128`, and `extend_f64_f128`. Compiler-builtins functions come from `compiler_builtins::float::extend`, with PowerPC aliases for f128 operations.

## Control Flow

Cfg attributes enable unstable `f16` and `f128` types only when the build script marks them available. `float_extend` runs f16 benches under `f16_enabled`, always runs f32-to-f64, and runs f128 extensions under `f128_enabled`. Each macro-generated bench performs correctness checks and Criterion timing.

## Dependencies

Dependencies include Criterion, `builtins_test::float_bench`, `compiler_builtins::float::extend`, target cfgs such as `no_sys_f16`, `no_sys_f16_f64_convert`, `no_sys_f16_f128_convert`, and inline aarch64 `fcvt` assembly for supported hardware conversions.

## Integration Points

This bench is registered as `float_extend` behind `walltime`. It relies heavily on `builtins-test/build.rs` because system f16/f128 extension symbols are unavailable or ABI-incompatible on several platforms.

## Risks

f16 and f128 are unstable and platform-dependent. System library behavior for f16/f128 may be missing or known-bad, so skip logic can affect what is actually compared. Inline assembly uses half/single/double register formatting that is target-sensitive.

## Test/Build Signals

Passing correctness checks before benchmarks signal compiler-builtins agrees with available references. Compile failures usually indicate unsupported f16/f128 cfgs or missing system symbols that should have been excluded.
