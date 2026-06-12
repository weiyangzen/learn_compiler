# Research: sources/rust/library/compiler-builtins/libm-test/src/builtins_wrapper.rs

## Purpose

This module wraps compiler-builtins internal functions in test-friendly Rust APIs whose names and signatures align with the shared operation list.

## Important APIs/Data Structures

`cb_op!` provides patterns for float operations, integer operations, comparisons, overflow-returning operations, division, divmod, shifts, and bit counts. The generated functions cover f16/f32/f64/f128 arithmetic and comparisons, float/int conversions, integer arithmetic, shifts, and count-zero helpers.

## Control Flow

Each macro invocation creates a public wrapper that delegates to the corresponding `compiler_builtins::float::*` or `compiler_builtins::int::*` function. Comparison wrappers convert ABI integer results to bool. Integer division/divmod wrappers define division-by-zero behavior by returning `MIN` values to simplify testing.

## Dependencies

Dependencies are `compiler_builtins` internals enabled by the manifest and cfgs for f16/f128 support.

## Integration Points

The path root `crate::builtins_wrapper` is emitted by `api-list-common::OpScope::BuiltinsPublic`, so macro-generated tests and utilities call these wrappers for compiler-builtins operations.

## Risks

Wrapper signatures must match `api-list-common`; drift causes compile errors or invalid test behavior. Division-by-zero behavior is test-specific and not necessarily the raw builtin ABI.

## Test/Build Signals

Signals are successful compilation of all generated operation modules and tests/benchmarks that call `builtins_wrapper` functions.
