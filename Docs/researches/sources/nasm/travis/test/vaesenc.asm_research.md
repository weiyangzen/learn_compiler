# Research: sources/nasm/travis/test/vaesenc.asm

## Purpose
This fixture tests AES, VAES, and VPCLMUL instruction encoding across 64-, 32-, and 16-bit assembly modes.

## Important APIs/Data Structures
It emits `aesenc`, `vaesenc`, `vpclmullqlqdq`, `vpclmulqdq`, and `vaesenclast` in repeated `bits 64`, `bits 32`, and `bits 16` blocks.

## Control Flow
Assembly proceeds linearly through the three mode blocks, using the same instruction set in each mode to catch mode-dependent encoding regressions.

## Dependencies
It depends on NASM instruction definitions for legacy AES, VAES, vector carryless multiply aliases, ZMM operands, immediate operand validation, and mode handling.

## Integration Points
The paired JSON assembles this as a flat binary with `-Ox`, producing `vaesenc.bin`.

## Risks
Potential regressions include disallowing ZMM VAES forms in non-64-bit modes, choosing wrong VEX/EVEX encodings, or mishandling the `vpclmullqlqdq` alias.

## Test/Build Signals
A stable `vaesenc.bin` under the harness signals that these encodings remain accepted and byte-stable across modes.
