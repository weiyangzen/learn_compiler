# Research: sources/rust/library/compiler-builtins/builtins-test/tests/cmp.rs

## Purpose
This file verifies floating-point comparison intrinsics, including unordered NaN behavior and ARM AEABI boolean comparison wrappers.

## Important APIs/Data Structures
Macros `cmp!` and `cmp2!` map expected comparison results to libgcc-style return values. Tests cover `__eq*2`, `__ne*2`, `__lt*2`, `__le*2`, `__gt*2`, `__ge*2`, and `__unord*2` variants for f16, f32, f64, and f128 when enabled.

## Control Flow
Each test fuzzes pairs of floats. Expected ordering is derived by testing NaN first, then less/equal/greater through native or apfloat fallback operations. Builtin results are compared against the exact integer convention. ARM-specific tests convert boolean comparisons to `i32` and expect zero for unordered comparisons.

## Dependencies
It depends on `builtins_test::*`, `apfloat_fallback!`, `compiler_builtins::float::cmp`, optional `f16`/`f128`, and target-specific ARM cfgs.

## Integration Points
The tested symbols are ABI contracts for compiler-emitted soft-float comparisons. PowerPC f128 maps `tf` symbols to `kf` aliases through cfg imports.

## Risks
Comparison return conventions vary by target, and unordered values intentionally differ for less/equal versus greater/equal families. Any change in NaN classification, signed zero handling, or f128 aliasing can break downstream codegen expectations.

## Test/Build Signals
Covered by `cargo test --package builtins-test`; ARM comparison wrappers are only built on `target_arch = "arm"`, and f128 tests require `f128_enabled`.
