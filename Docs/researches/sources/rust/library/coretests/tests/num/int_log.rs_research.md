# Research: sources/rust/library/coretests/tests/num/int_log.rs

## Purpose
This file tests integer logarithm APIs: `checked_ilog`, `checked_ilog2`, `checked_ilog10`, `ilog`, `ilog2`, and `ilog10`. It covers valid results, zero/negative handling, base validation, and decimal power boundaries.

## Important APIs and Data Structures
The helper `round_down_imprecise(f32) -> u32` computes expected logarithm floors while tolerating small floating-point imprecision. The `ilog10_loop!` macro generates boundary checks around powers of ten for unsigned integer types.

## Control Flow
`checked_ilog` verifies selected large powers and edge cases, then sweeps small signed and unsigned ranges against floating-point expected values when not running under Miri. `checked_ilog2` and `checked_ilog10` do analogous checks for base 2 and base 10. The `ilog10_u*` tests validate exact decimal-boundary behavior for `u8`, `u16`, `u32`, `u64`, and `u128`. The final tests assert panic messages for zero arguments and invalid bases.

## Dependencies
The file uses primitive integer logarithm methods and `f32` logarithms only for expected-value generation in sweeps. Miri gates skip expensive exhaustive loops.

## Integration Points
This is standalone numeric API coverage within `coretests/tests/num`. It complements the signed integer macro suite, which does not deeply exercise integer logarithms.

## Risks
Expected values for range sweeps depend on floating-point approximations, hence the explicit imprecision adjustment. Miri skips broader loops, reducing coverage in interpreter runs. Panic-message assertions can fail if diagnostics intentionally change.

## Test/Build Signals
Passing tests indicate integer logarithm methods return correct floor values for representative and swept ranges, return `None` for checked invalid inputs, and panic with the expected messages for unchecked invalid inputs.
