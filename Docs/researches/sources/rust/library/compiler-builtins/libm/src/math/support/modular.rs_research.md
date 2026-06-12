# Research: sources/rust/library/compiler-builtins/libm/src/math/support/modular.rs

## Purpose
This module computes `(x << e) % y` for large exponent shifts without constructing unbounded integers. It is intended for floating-point remainder algorithms such as `fmod`.

## Important APIs/Data Structures
`linear_mul_reduction<U>` is the public entry point. Internal `Reducer<U>` stores `m = 2n`, reduction remainder parameter `r`, and `_2xq`, an implicit encoding of `2 * x * q`.

## Control Flow
The public function handles power-of-two divisors directly, shifts the divisor until it has two leading zeros, constructs a `Reducer`, performs repeated `word_reduce` steps for large exponents, finishes with `shift_reduce`, then corrects the partial remainder and undoes the earlier divisor shift. `Reducer::new` computes quotient/remainder constants using `checked_narrowing_div_rem`. `partial_remainder`, `shift_reduce`, and `word_reduce` maintain the encoded remainder invariant.

## Dependencies
It depends on `NarrowingDiv`, `DInt`, `HInt`, and `Int` support traits. It assumes unsigned integer semantics via `Int<Unsigned = U>`.

## Integration Points
Math routines needing exact binary modular reduction can call `linear_mul_reduction` for primitive or custom wide unsigned integers. It relies on narrowing division from the integer trait submodule.

## Risks
The public function asserts preconditions: `y <= U::MAX >> 2` and `x < 2y`. Internal invariants are mathematically dense; small arithmetic changes risk breaking reduction bounds.

## Test/Build Signals
Unit tests validate reducer operations over `u8`, reduction over `u8`, and selected/iterated `u128` cases including power-of-two divisors.
