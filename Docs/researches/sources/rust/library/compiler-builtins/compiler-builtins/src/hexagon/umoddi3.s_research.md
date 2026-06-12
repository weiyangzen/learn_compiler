# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/umoddi3.s

## Purpose
Implements unsigned 64-bit remainder for Hexagon as `__hexagon_umoddi3`, with `__qdsp_umoddi3` alias.

## Important APIs/Data Structures
Register pairs carry the dividend, divisor, shifted divisor, quotient bit, and current remainder. The remainder is returned in `r1:0`.

## Control Flow
The code compares divisor to dividend, aligns the divisor using leading-zero counts, and performs a restoring subtract loop. Unlike quotient-only division, it preserves and returns the residual dividend/remainder after the loop.

## Dependencies
Uses Hexagon pair shifts, unsigned compares, `cl0`, `loop0`, `vmux`, and function macros.

## Integration Points
Resolves compiler-emitted unsigned 64-bit modulo calls on Hexagon.

## Risks
Loop count/alignment errors affect only some operand ranges, especially high-bit divisors. Division by zero is not explicitly handled. Returning the wrong pair after quotient computation would be an ABI-visible error.

## Test/Build Signals
Tests should cover zero dividend, divisor larger than dividend, equal operands, exact multiples, maximum values, powers of two, and QDSP alias resolution.
