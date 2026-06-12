# Research: sources/rust/library/compiler-builtins/builtins-test/tests/mul.rs

## Purpose
This test validates integer multiplication, overflow-reporting multiplication, and floating-point multiplication intrinsics.

## Important APIs/Data Structures
Macros `mul!`, `overflowing_mul!`, and `float_mul!` generate tests for `__muldi3`, `__multi3`, `__mulosi4`, `__mulodi4`, `__muloti4`, Rust 128-bit mulo symbols, and float symbols `__mulhf3`, `__mulsf3`, `__muldf3`, `__multf3`/`__mulkf3`.

## Control Flow
Integer tests fuzz pairs and compare against `wrapping_mul`. Overflowing tests compare both product and overflow flag. The special `overflowing_mul_u128` test checks unsigned and signed Rust 128-bit helper symbols in the same fuzz pass. Float tests compare exact representations against native/apfloat multiplication.

## Dependencies
It depends on `builtins_test::*`, `compiler_builtins::int::mul`, `compiler_builtins::float::mul`, `compiler_builtins::support::Float`, and `core::ops::Mul`.

## Integration Points
The tested symbols are compiler runtime multiplication libcalls and Rust-specific 128-bit overflow helpers. PowerPC f128 aliases are accounted for in implementation/test cfgs.

## Risks
ARM float tests are cfg-disabled for native support gaps noted in comments. Exact float representation comparisons make NaN payloads, signed zero, and rounding visible. Reusing the same overflow flag variable in the u128/i128 combined test requires each builtin to overwrite it correctly.

## Test/Build Signals
Run by `builtins-test` in CI under feature/profile permutations. Panics include symbol, operands, expected tuple/value, and builtin tuple/value.
