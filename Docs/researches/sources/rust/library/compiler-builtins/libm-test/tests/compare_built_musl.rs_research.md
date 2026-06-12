# Research: sources/rust/library/compiler-builtins/libm-test/tests/compare_built_musl.rs

## Purpose

Compares crate routines against corresponding Musl math functions when the `build-musl` feature is enabled. It uses several input generators to catch broad random behavior, edge behavior, quick-space coverage, and explicit basis cases.

## Important APIs/Data Structures

`BASIS` is `CheckBasis::Musl`. `musl_runner<Op>` calls the Musl function via `TupleCall`, calls the crate routine with panic interception, and validates the crate result against Musl. The `musl_tests!` macro emits four tests per operation: case list, random, edge case, and quickspace.

## Control Flow

For each macro-emitted routine, the test constructs a `CheckCtx` with the relevant `GeneratorKind`, obtains cases from `case_list`, `random`, `edge_cases`, or `spaced`, then loops through `musl_runner`. The `for_each_function!` invocation skips functions Musl does not provide, f16/f128 groups, compiler-builtins-only operations, and currently unsupported integer-input routines.

## Dependencies

The file depends on `musl_math_sys` for C-compatible Musl functions, `libm_test` generators and traits, `paste` for names, and macro operation metadata. It uses `precision.rs` indirectly through `CheckOutput` and `CheckCtx` default ULP.

## Integration Points

This suite is a second implementation oracle for normal libm symbols and complements MPFR tests. It is useful where MPFR is unavailable or where comparing against a C libm implementation is specifically desired.

## Risks

Musl is not always correctly rounded and may differ in NaN/sign/domain behavior, so validation depends on precision overrides. Skip lists must be maintained when functions are added or Musl coverage changes. The entire file is cfg-gated, so it provides no signal unless `build-musl` is enabled.

## Test/Build Signals

Build signals include missing Musl symbols, signature mismatches, or missing generator support for selected operations. Runtime signals are per-generator test failures with detailed `CheckOutput` context and logged iteration counts.
