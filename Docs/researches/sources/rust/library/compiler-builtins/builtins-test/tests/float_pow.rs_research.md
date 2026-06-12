# Research: sources/rust/library/compiler-builtins/builtins-test/tests/float_pow.rs

## Purpose
This test checks floating-point integer-power intrinsics such as `__powisf2`, `__powidf2`, and f128 variants.

## Important APIs/Data Structures
The `pow!` macro generates tests with a per-type relative tolerance and system-availability cfg. It derives integer exponents from fuzzed float bit patterns rather than fuzzing `i32` directly.

## Control Flow
For each fuzzed `(x, y)` pair, the test skips subnormal inputs and NaN bases, extracts an exponent-shaped `i32` from `y`, compares `x.powi(n)` with the builtin, and accepts exact equality, both-small absolute tolerance, or relative quotient within tolerance.

## Dependencies
It depends on `builtins_test::*`, `compiler_builtins::float::pow`, and `compiler_builtins::support::Float`. f128 tests require `f128_enabled` and system f128 support.

## Integration Points
The tested symbols are compiler runtime helpers for exponentiation by signed integer. PowerPC uses `__powikf2` through the same test macro.

## Risks
The test is approximate because host `powi` has known indeterminacy. There is no apfloat fallback for power, so cfg availability directly controls coverage. The `x86_no_sse2` skip hides a known i586 failure for `powidf2`.

## Test/Build Signals
Included in `builtins-test` when cfgs allow. Failures show the function, base, exponent, system result, and builtin result.
