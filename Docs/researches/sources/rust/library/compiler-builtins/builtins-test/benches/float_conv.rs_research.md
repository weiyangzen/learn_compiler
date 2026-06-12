# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_conv.rs

## Purpose

This Criterion benchmark validates and times integer/float conversion intrinsics across unsigned, signed, and f128-capable cases.

## Important APIs/Data Structures

The file uses many `float_bench!` invocations for conversions between `u32`, `u64`, `u128`, `i32`, `i64`, `i128` and `f32`, `f64`, and cfg-gated `f128`. Compiler-builtins paths come from `compiler_builtins::float::conv`, including `__float*`, `__fix*`, and `__fixuns*` symbols, with PowerPC aliases for some f128 conversions.

## Control Flow

Bench definitions are grouped by unsigned-int-to-float, signed-int-to-float, float-to-unsigned-int, and float-to-signed-int. `float_conv` creates Criterion, invokes the core f32/f64 conversions, and invokes f128 conversions when `f128_enabled` is set. The macro performs correctness checks before timing.

## Dependencies

Dependencies are Criterion, `builtins_test::float_bench`, `compiler_builtins::float::conv`, target cfg flags such as `f128_enabled` and `no_sys_f16_f128_convert`, and inline assembly for selected x86_64/aarch64 conversion instructions.

## Integration Points

This is the `float_conv` bench target requiring `walltime`. It relies on `builtins-test/build.rs` to set cfgs for platform-specific missing system f16/f128 conversion symbols and on shared `TestIO` implementations for mixed float/integer input generation.

## Risks

Conversions have many platform-specific ABI and availability differences, especially f128 and 128-bit integer conversions. Some macro entries use no inline assembly fallback, so system-symbol availability is the main external reference. Benchmark coverage must be checked when adding new conversions because the file defines more macro cases than are invoked in the `float_conv` driver for non-f128 paths.

## Test/Build Signals

Passing pre-benchmark assertions signal agreement between compiler-builtins and available system/assembly references. Compile/link failures indicate missing conversion symbols, wrong cfg exclusions, or unsupported f128 on the target.
