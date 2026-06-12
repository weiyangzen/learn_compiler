# Research: sources/rust/library/compiler-builtins/libm/src/math/support/int_traits.rs

## Purpose
This module unifies primitive and custom integer operations behind traits used by generic math support code. It abstracts signedness, exact/lossy casts, double-width and half-width relationships, and arithmetic primitives.

## Important APIs/Data Structures
`MinInt` provides width, sign, extrema, and minimal bit operations. `Int` extends it with arithmetic, shifts, wrapping/overflowing/carrying operations, casts, and bit queries. `DInt` exposes high/low halves of double-width integers. `HInt` provides widening, high widening, and widening multiplication. `CastInto` and `CastFrom` document exact versus lossy casts. `NarrowingDiv` is re-exported from the submodule.

## Control Flow
`int_impl!` and `int_impl_common!` implement `MinInt` and `Int` for primitive signed/unsigned pairs. `impl_d_int!` and `impl_h_int!` wire primitive half/double-width relationships. `cast_into!` and `cast_into_float!` generate conversion impls, using debug assertions outside compiler-builtins mode.

## Dependencies
It uses `core::{cmp, fmt, ops}` and `crate::support::DisplayHex`. The `narrowing_div` submodule depends on these traits and custom `u256`.

## Integration Points
The traits are central to wide integer arithmetic, modular reduction, generic float bit logic, hex formatting, and tests that need one algorithm across several integer widths.

## Risks
Unsigned `abs` and `unsigned_abs` are deliberately `unimplemented!`, so generic callers must avoid those paths for unsigned types. Cast correctness is only asserted in debug/non-compiler-builtins configurations. Associated-type complexity makes accidental recursion or unstable bounds a concern.

## Test/Build Signals
Coverage is mostly through downstream tests in wide integer, float trait, modular reduction, and narrowing division modules rather than local tests in this file.
