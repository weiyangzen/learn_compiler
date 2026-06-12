# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/udivmoddi4.s

## Purpose
Implements combined unsigned 64-bit division and remainder for Hexagon as `__hexagon_udivmoddi4`, with `__qdsp_udivmoddi4` alias.

## Important APIs/Data Structures
The dividend/divisor use register pairs. The quotient is returned in `r1:0`; the remainder is also computed and stored through the ABI-provided remainder pointer when present, matching compiler-rt `udivmod` conventions.

## Control Flow
The function performs unsigned long division similarly to `udivdi3.s`: compare, align by leading zeros, iterate conditional subtracts, and produce quotient and remainder. It additionally handles the remainder output path before returning.

## Dependencies
Uses Hexagon pair arithmetic, memory store for the remainder result, `loop0`, and `FUNCTION_BEGIN`/`FUNCTION_END`.

## Integration Points
Called by higher-level unsigned and signed division/rem routines when both quotient and remainder are needed. It is part of the compiler runtime ABI for 64-bit `udivmod`.

## Risks
The remainder pointer ABI must match caller expectations. A null/optional remainder convention mismatch would corrupt memory. Division-by-zero behavior is not explicitly separated.

## Test/Build Signals
Tests should validate quotient and stored remainder together, including null or absent remainder handling if ABI permits, plus divisor-larger, equal, high-bit, and exact-division cases.
