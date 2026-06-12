# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_cmp.rs

## Purpose

This Criterion benchmark validates and times floating-point comparison intrinsics for greater-than and unordered checks.

## Important APIs/Data Structures

The benchmark uses `float_bench!`, `compiler_builtins::float::cmp`, and `CmpResult`. The helper `gt_res_eq` normalizes greater-than results because these symbols are compared by sign/zero behavior rather than exact integer value, with a workaround for older 64-bit `CmpResult` return-width behavior.

## Control Flow

Macro invocations generate benches for `cmp_f32_gt`, `cmp_f32_unord`, `cmp_f64_gt`, `cmp_f64_unord`, and cfg-gated f128 variants. The generated code checks compiler-builtins against system symbols and inline assembly where provided, then runs Criterion benchmark groups. `float_cmp` invokes all available generated functions.

## Dependencies

Dependencies include Criterion, `builtins_test::float_bench`, `compiler_builtins::float::cmp`, target cfgs, and inline assembly for x86_64 (`ucomiss`, `ucomisd`, `seta`, `setp`) and aarch64 (`fcmp`, `cset`).

## Integration Points

It is wired as the `float_cmp` bench requiring `walltime`. It uses build-script cfgs for f128 and no-system-symbol exclusions and shared skip logic from `builtins-test/src/bench.rs`.

## Risks

Comparison intrinsics have subtle NaN and unordered semantics, and different system implementations may encode comparison results differently. Inline assembly constraints and condition-code choices are target-sensitive. The normalization helper is necessary but can hide value-width issues if future ABI expectations change.

## Test/Build Signals

Passing pre-benchmark assertions indicate semantic agreement for generated vectors. Compile failures usually indicate missing comparison symbols, f128 cfg mistakes, or target assembly incompatibility.
