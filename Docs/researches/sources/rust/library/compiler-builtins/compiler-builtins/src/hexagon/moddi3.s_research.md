# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/moddi3.s

## Purpose
Implements signed 64-bit remainder for Hexagon as `__hexagon_moddi3`, with `__qdsp_moddi3` alias.

## Important APIs/Data Structures
Dividend and divisor are 64-bit register pairs. The routine tracks the original dividend sign in `p3`, uses pair registers for shifted divisor and quotient bit, and returns the remainder in `r1:0`.

## Control Flow
The algorithm takes absolute values, aligns the divisor using leading-zero counts, and performs a long-division subtract loop. It keeps the evolving remainder in `r3:2`; at return it moves that remainder to `r1:0` and conditionally negates it if the original dividend was negative.

## Dependencies
Uses Hexagon pair arithmetic, `cl0`, `loop0`, `vmux`, conditional branches, and function macros from `func_macro.s`.

## Integration Points
Resolves signed 64-bit modulo libcalls for Hexagon and provides the QDSP compatibility name.

## Risks
The remainder sign must follow the dividend, not the divisor. Edge cases around `i64::MIN`, divisor magnitude larger than dividend, and zero divisor are target-sensitive. Loop alignment errors can produce plausible but wrong remainders.

## Test/Build Signals
Tests should cover sign combinations, `a % b` where `|a| < |b|`, exact multiples, maximum/minimum operands, divisor `1` and `-1`, and alias symbol availability.
