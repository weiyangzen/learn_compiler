# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/udivdi3.s

## Purpose
Implements unsigned 64-bit integer division for Hexagon as `__hexagon_udivdi3`, with `__qdsp_udivdi3` alias.

## Important APIs/Data Structures
Dividend and divisor are register pairs, quotient is returned in `r1:0`, and temporary register pairs hold shifted divisor, quotient bit, and current remainder.

## Control Flow
The routine compares divisor and dividend, returns zero if the divisor is larger, aligns the divisor via leading-zero count difference, then executes a restoring long-division loop that conditionally subtracts and accumulates quotient bits.

## Dependencies
Uses Hexagon unsigned pair compares, `cl0`, pair shifts, `loop0`, `vmux`, and function macros.

## Integration Points
Provides Hexagon's assembly implementation for `__udivdi3`, used by compiler-generated unsigned 64-bit division calls.

## Risks
No explicit divide-by-zero path is present. Alignment count and loop trip count are high-risk for boundary values such as high-bit divisors or equal operands.

## Test/Build Signals
Tests should cover zero dividend, divisor larger than dividend, equal operands, high-bit operands, exact and inexact divisions, divisor one, and alias resolution.
