# Research: sources/rust/library/compiler-builtins/builtins-test/tests/addsub.rs

## Purpose
This integration test validates integer and floating-point addition/subtraction intrinsics exported by `compiler-builtins`.

## Important APIs/Data Structures
Macros `sum!`, `overflowing_sum!`, and `float_sum!` generate tests for `__rust_u128_add`, `__rust_i128_add`, overflow-reporting Rust 128-bit add/sub symbols, and float symbols such as `__addsf3`, `__subdf3`, and f128 PowerPC aliases.

## Control Flow
Integer tests call `fuzz_2(N, ...)`, compare builtin results to `wrapping_add`, `wrapping_sub`, or `overflowing_*`, and panic with symbol-specific diagnostics on mismatch. Float tests use `fuzz_float_2`, compute expected results through `apfloat_fallback!`, then compare exact representations with `Float::eq_repr`.

## Dependencies
The file depends on `builtins_test::*`, `compiler_builtins::int::addsub`, `compiler_builtins::float::{add, sub}`, `core::ops::{Add, Sub}`, and optional `f16`/`f128` features.

## Integration Points
It exercises public ABI names consumed by LLVM/libgcc lowering and Rust 128-bit arithmetic support. ARM and PowerPC naming is handled through cfg-conditioned symbol choices in the implementation modules.

## Risks
Float tests are exact-representation checks, so NaN quieting, signed zero, and rounding changes surface immediately. The module is skipped under `x86_no_sse2` for float paths, so target cfgs can hide regressions if misconfigured.

## Test/Build Signals
Run by the main `builtins-test` suite in `ci/run.sh` across release/debug, C-backed, and no-default-feature modes. Failures identify the intrinsic name, operands, expected value, and builtin value.
