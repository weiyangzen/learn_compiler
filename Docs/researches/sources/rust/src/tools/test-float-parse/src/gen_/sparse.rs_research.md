# Research: sources/rust/src/tools/test-float-parse/src/gen_/sparse.rs

## Purpose

This module generates sparse binary patterns with a small number of one bits, both as integer decimal strings and as float bit patterns formatted in exponential notation.

## Important APIs and Data Structures

Important structures are `FewOnesInt<F>`, `FewOnesFloat<F>`, the compile-time `POWERS_OF_TWO` table, and the `pow_iter!` macro. `FewOnesInt` emits `F::Int`; `FewOnesFloat` wraps it and emits `F`.

## Control Flow

`FewOnesInt::new` forms all triples of powers of two within the float integer width and ORs them together. `FewOnesFloat::next` converts those sparse integer bit patterns to floats with `F::from_bits`. Each generator writes either decimal integer text or exponential float text.

## Dependencies

Dependencies are the crate's `Float`, `Generator`, `Int`, `BoxGenIter`, standard formatting, and `TryFrom<u128>` for converting powers into the float's integer type.

## Integration Points

It integrates as `few ones int` and `few ones float` generators, targeting parser behavior around sparse significands, exponents, and special bit-pattern neighborhoods.

## Risks

Risks include duplicate generated values because different triples can OR to the same pattern, even though the generator comment says patterns should be unique. Total count reflects combinations, not necessarily unique outputs.

## Test and Build Signals

Signals are executed-count consistency and validation failures for sparse decimal or sparse float exponential strings. Targeted filters can isolate either integer or float sparse cases.
