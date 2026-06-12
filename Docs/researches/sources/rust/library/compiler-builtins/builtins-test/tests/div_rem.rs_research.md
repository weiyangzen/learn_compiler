# Research: sources/rust/library/compiler-builtins/builtins-test/tests/div_rem.rs

## Purpose
This file tests integer division/remainder helper intrinsics and floating-point division intrinsics.

## Important APIs/Data Structures
The `test!` macro generates checks for `__udivmodsi4`, `__divmodsi4`, `__udivmoddi4`, `__divmoddi4`, `__udivmodti4`, and `__divmodti4`. It separately tests `u128_divide_sparc`. The `float!` macro covers `__divsf3`, `__divdf3`, and f128 `tf`/`kf` variants.

## Control Flow
Integer tests fuzz pairs, skip zero divisors, call unsigned division with an output remainder pointer, then verify `lhs == rhs * quo + rem` and `rem < rhs`. Signed tests additionally check remainder sign and divisor magnitude constraints. Float tests compare builtin division against native/apfloat fallback and skip ARM subnormal mismatches caused by SIMD flushing.

## Dependencies
It depends on `builtins_test::*`, `compiler_builtins::int::{sdiv, udiv}`, `compiler_builtins::float::div`, `compiler_builtins::support::Float`, `core::ops::Div`, and f128 support.

## Integration Points
The integer symbols are compiler runtime division libcalls for 32/64/128-bit values. The float symbols integrate with soft-float codegen and ARM AEABI aliases in implementation.

## Risks
Division is explicitly called out as edge-case-heavy, so reducing fuzz breadth can miss algorithmic failures. Signed `MIN / -1`-style wrapping semantics and remainder sign rules are subtle. Float f128 tests have cfg exclusions for known LLVM runtime issues.

## Test/Build Signals
Covered by `builtins-test` with `N` iterations. CI runs both debug and release; release x86_64 gives the heavy million-iteration pass.
