# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_trunc.rs

## Purpose

This Criterion benchmark validates and times float narrowing conversions, including f32/f64-to-f16, f64-to-f32, and f128-to-smaller types where supported.

## Important APIs/Data Structures

The file uses `float_bench!` for `trunc_f32_f16`, `trunc_f64_f16`, `trunc_f64_f32`, `trunc_f128_f16`, `trunc_f128_f32`, and `trunc_f128_f64`. Compiler-builtins functions come from `compiler_builtins::float::trunc`, with PowerPC f128 aliases.

## Control Flow

Cfg attributes enable unstable f16/f128 types only when available. `float_trunc` runs f16 truncations under `f16_enabled`, always runs f64-to-f32, and runs f128 truncations under `f128_enabled`, with f128-to-f16 additionally requiring f16. Macro-generated code checks correctness before running Criterion timings.

## Dependencies

Dependencies include Criterion, `builtins_test::float_bench`, `compiler_builtins::float::trunc`, target cfgs for missing system symbols, and inline assembly for x86_64 `cvtsd2ss` and aarch64 `fcvt`.

## Integration Points

This bench target requires `walltime` and depends on `builtins-test/build.rs` for platform exclusions like missing f16/f64 conversion symbols or f128 support. It shares input generation and equality checking with the other float benches.

## Risks

Rounding behavior, NaNs, signed zero, underflow, and overflow make narrowing conversions sensitive. System f16/f128 symbols are known to be unavailable or incorrect on several targets, so cfg/skip logic is part of the benchmark's correctness.

## Test/Build Signals

Passing correctness checks signal agreement with available references. Compile/link failures usually indicate a missing symbol was not excluded or an unstable float type was enabled for an unsupported target.
