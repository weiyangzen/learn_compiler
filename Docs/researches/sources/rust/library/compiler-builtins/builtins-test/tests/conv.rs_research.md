# Research: sources/rust/library/compiler-builtins/builtins-test/tests/conv.rs

## Purpose
This integration test validates conversions among integers and floating-point types: integer-to-float, float-to-integer, float extension, and float truncation.

## Important APIs/Data Structures
Macros `i_to_f!`, `f_to_i!`, and `f_to_f!` generate large symbol matrices for `__float*`, `__fix*`, `__extend*`, and `__trunc*` intrinsics. Expected values come from native casts where available and `rustc_apfloat` conversion methods otherwise.

## Control Flow
Integer-to-float tests fuzz integers, compute expected float results, optionally verify nearest-even rounding by checking adjacent ULP conversions, then compare bit representations. Float-to-int tests skip NaN because the operation is undefined, then compare conversion outputs. Extension/truncation tests fuzz source floats and check exact target representation.

## Dependencies
It depends on `builtins_test::*`, `compiler_builtins::float::{conv, extend, trunc}`, `compiler_builtins::support::Float`, `rustc_apfloat::{Float, FloatConvert}`, and f16/f128 cfg gates.

## Integration Points
These tests validate ABI symbols used by LLVM for soft-float lowering and PowerPC `kf` aliases. They also exercise Apple f16 ABI helper symbols indirectly through implementation coverage.

## Risks
Native platform conversions have known rounding bugs on i686 and little-endian PowerPC64, so the test contains explicit cfg exceptions. NaN, out-of-range integer conversions, and missing system f128 support are controlled by cfgs and must remain accurate.

## Test/Build Signals
Run under `builtins-test` feature/profile permutations in CI. Panics include the intrinsic name, input, expected value, and builtin value; rounding-specific failures include neighboring ULP diagnostics.
