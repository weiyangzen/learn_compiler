# Research: sources/rust/src/tools/test-float-parse/src/gen_/exponents.rs

## Purpose

This module generates decimal strings with small and large exponent ranges to stress parser behavior around scientific notation, overflow, underflow, and sign handling.

## Important APIs and Data Structures

Important data structures are `SmallExponents<F>` and `LargeExponents<F>`, both implementing `Generator<F>` with boxed iterator aliases. Constants define coefficient and exponent ranges, and write contexts are coefficient/exponent tuples plus sign for large cases.

## Control Flow

`SmallExponents::new` flat-maps exponents and signed coefficients into strings like `-123e45`. `LargeExponents::new` combines larger unsigned coefficients, high positive exponents, and both signs. `write_string` performs the final decimal text rendering.

## Dependencies

Dependencies are `BoxGenIter`, `Float`, `Generator`, standard ranges, and formatting. No random state is used, so output is deterministic and countable.

## Integration Points

The module integrates with `register_float` as two named generators: `small exponents` and `large positive exponents`. The validator consumes their strings for every registered float type.

## Risks

Risks include inaccurate `total_tests` math if ranges change and overlarge ranges that can starve other tests. The large exponent set intentionally focuses on positive exponents, so it should not be mistaken for full exponent coverage.

## Test and Build Signals

Signals are registration counts, progress bar totals matching executed totals, and failures in parser validation for exponent-bearing input.
