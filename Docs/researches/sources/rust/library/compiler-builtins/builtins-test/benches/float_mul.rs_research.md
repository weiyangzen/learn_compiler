# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_mul.rs

## Purpose

This Criterion benchmark validates and times floating-point multiplication intrinsics.

## Important APIs/Data Structures

The file defines `mul_f32`, `mul_f64`, and cfg-gated `mul_f128` using `float_bench!`. Compiler-builtins functions include `mul::__mulsf3`, `mul::__muldf3`, and `mul::__multf3` or PowerPC `__mulkf3`.

## Control Flow

Each generated function runs correctness comparisons over test vectors, then creates benchmark entries for compiler-builtins, system symbols, and inline assembly when available. `float_mul` runs all supported generated benches and is exported via `criterion_main!`.

## Dependencies

Dependencies include Criterion, `builtins_test::float_bench`, `compiler_builtins::float::mul`, system symbols, and x86_64/aarch64 assembly (`mulss`, `mulsd`, `fmul`).

## Integration Points

It is the `float_mul` bench target behind the `walltime` feature. It shares input generation, f128 cfg handling, and comparison policy with the broader builtins benchmark suite.

## Risks

Multiplication edge cases include NaN payload behavior, signed zero, infinities, and f128 ABI naming. Assembly snippets are only available on selected architectures and must match the tested operation exactly.

## Test/Build Signals

A successful run means compiler-builtins agrees with references for generated inputs and produces Criterion timings. Build failures point to missing symbols, cfg drift, or assembly incompatibility.
