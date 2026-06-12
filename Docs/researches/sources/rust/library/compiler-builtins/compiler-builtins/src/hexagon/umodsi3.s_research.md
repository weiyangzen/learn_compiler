# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/umodsi3.s

## Purpose
Implements unsigned 32-bit remainder for Hexagon as `__hexagon_umodsi3`, with `__qdsp_umodsi3` alias.

## Important APIs/Data Structures
Scalar registers hold dividend, divisor, shifted divisor, and remainder. Predicates control unsigned subtract decisions.

## Control Flow
The routine returns the dividend unchanged when the divisor is larger, otherwise aligns the divisor and iteratively subtracts while shifting down. The final remainder is returned in `r0`.

## Dependencies
Uses Hexagon scalar arithmetic, `cl0`, unsigned comparisons, `loop0`, and the shared function macros.

## Integration Points
Provides the Hexagon-specific implementation for unsigned 32-bit modulo runtime calls.

## Risks
Unsigned comparison direction, final remainder register choice, and zero-divisor behavior are the main risk points. Power-of-two divisors and equal operands are useful boundary checks.

## Test/Build Signals
Tests should cover dividend zero, divisor one, divisor larger than dividend, exact multiples, maximum values, powers of two, and exported QDSP alias presence.
