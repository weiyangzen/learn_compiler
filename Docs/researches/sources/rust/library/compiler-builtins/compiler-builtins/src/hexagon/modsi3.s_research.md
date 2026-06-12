# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/modsi3.s

## Purpose
Implements signed 32-bit remainder for Hexagon as `__hexagon_modsi3`, with `__qdsp_modsi3` alias.

## Important APIs/Data Structures
Scalar registers hold operands and remainder. The original dividend sign is preserved in a predicate so the final remainder can be negated. Shifted divisor and quotient-bit state are stored in general registers.

## Control Flow
The routine converts operands to positive magnitudes, handles the divisor-larger-than-dividend case, aligns the divisor using `cl0`, and iteratively subtracts while shifting down. It returns the current remainder, negated if the dividend was negative.

## Dependencies
Uses Hexagon scalar arithmetic, compare predicates, shifts, `loop0`, and `FUNCTION_BEGIN`/`FUNCTION_END`.

## Integration Points
Provides the Hexagon-specific implementation for signed 32-bit modulo calls emitted by compiler lowering.

## Risks
Remainder sign and early-return behavior are the main correctness hazards. There is no Rust-level division-by-zero handling, so trap/undefined behavior must match the target runtime convention.

## Test/Build Signals
Build should emit `__hexagon_modsi3` and `__qdsp_modsi3`. Tests should cover negative dividends, negative divisors, exact multiples, small dividends, `i32::MIN`, and divisor magnitude edge cases.
