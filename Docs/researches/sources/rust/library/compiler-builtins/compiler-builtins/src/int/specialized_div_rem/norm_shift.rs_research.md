# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/int/specialized_div_rem/norm_shift.rs

## Purpose
Defines `impl_normalization_shift!`, a macro that creates helper functions for computing how far to shift divisors during division normalization.

## Important APIs/Data Structures
Macro parameters include function name, whether to use leading-zero operations, bit width, unsigned type, and signed type. Generated functions take `(duo, div, full_normalization)` and return a `usize` shift.

## Control Flow
The generated function computes the leading-bit relationship between dividend and divisor. With leading-zero support it uses count differences; otherwise it uses comparisons and shifts. `full_normalization` requests a stronger invariant for algorithms that need the dividend and divisor normalized beyond the minimal quotient-position shift.

## Dependencies
Depends on either leading-zero helpers or portable integer comparisons/shifts. It is consumed by the division algorithm macros in sibling files.

## Integration Points
Used by `binary_long`, `delegate`, and `mod.rs`-generated division functions to align operands before iterative division.

## Risks
A one-bit mistake here propagates into every division algorithm using it. The `full_normalization` flag has documented invariants that new algorithms can accidentally rely on incorrectly.

## Test/Build Signals
Tests should directly or indirectly validate shifts for equal operands, dividend just below/above divisor, high-bit operands, and full-normalization paths.
