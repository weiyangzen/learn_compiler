# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/udivmodsi4.s

## Purpose
Implements combined unsigned 32-bit division and remainder for Hexagon as `__hexagon_udivmodsi4`, with `__qdsp_udivmodsi4` alias.

## Important APIs/Data Structures
Scalar registers carry dividend, divisor, quotient, and remainder. The combined ABI returns quotient and communicates remainder according to the Hexagon/compiler-rt calling convention for this symbol.

## Control Flow
The routine checks for divisor greater than dividend, initializes quotient state, aligns divisor and quotient bit with leading-zero counts, and loops over conditional subtract/accumulate steps. Final quotient and remainder are arranged for return.

## Dependencies
Uses Hexagon scalar arithmetic, predicates, shifts, `loop0`, and function macros.

## Integration Points
Used by unsigned division and modulo lowering when both results are desired. Signed division helpers can build on unsigned division behavior.

## Risks
Combined-return ABI mistakes are more likely than arithmetic mistakes because quotient and remainder must be placed exactly where callers expect. Division by zero is not guarded.

## Test/Build Signals
Tests should check quotient and remainder for normal cases, exact division, divisor larger than dividend, dividend zero, divisor one, maximum operands, and symbol aliasing.
