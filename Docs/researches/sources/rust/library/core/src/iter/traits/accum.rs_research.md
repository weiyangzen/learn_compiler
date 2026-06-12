# Research: sources/rust/library/core/src/iter/traits/accum.rs

## Purpose
This file defines the arithmetic accumulation traits used by `Iterator::sum` and `Iterator::product`, then implements them for primitive numeric types, wrapping/saturating wrappers, floats, `Result`, and `Option`.

## Important APIs/data structures
- `Sum<A = Self>`: creates `Self` by summing iterator items of type `A`.
- `Product<A = Self>`: creates `Self` by multiplying iterator items of type `A`.
- Macro families generate impls for integers, `Wrapping<T>`, `Saturating<T>`, and floats.
- `Result<T, E>` and `Option<T>` impls use `iter::try_process` to short-circuit on `Err` or `None`.

## Control flow
Primitive implementations fold with additive identity `0` or `-0.0` for floats, and multiplicative identity `1` or `1.0`. Integer and wrapping folds inherit overflow checks. Saturating wrapper folds use the wrapper arithmetic. `Result` and `Option` accumulation process successful/present values through the inner `Sum`/`Product` implementation and stop on the first failure/absence.

## Dependencies
The file depends on `crate::iter` for `try_process`, and on `num::{Saturating, Wrapping}` for wrapper implementations.

## Integration points
These traits are called by `Iterator::sum` and `Iterator::product`. They also define diagnostics for missing implementations, so type inference and error reporting for collection-like arithmetic depend on this file.

## Risks
Overflow and identity choices are observable. Float sum starts at negative zero, which preserves existing behavior. Short-circuit behavior for saturating wrappers is explicitly unspecified, so consumers requiring exact short-circuiting should use `fold`. `Result`/`Option` implementations must avoid evaluating after the first failure.

## Test/build signals
Tests should cover primitive owned and referenced inputs, overflow behavior under debug/release expectations, `Wrapping` and `Saturating` arithmetic, float identity behavior, and `Result`/`Option` short-circuiting for both sum and product.
