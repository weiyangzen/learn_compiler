# Research: sources/yasm/libyasm/tests/unary.asm

## Purpose
Tests unary bitwise-not and arithmetic-negation expression folding in x86 immediates.

## Important APIs/Data Structures
Uses `[bits 32]`, `mov eax, ~0`, `mov eax, ~5`, `mov ebx, -0`, and `mov ebx, -5`.

## Control Flow
Each instruction requires immediate expression parsing, unary operation simplification, and encoding into a 32-bit move immediate.

## Dependencies
Depends on NASM expression parser, intnum arithmetic, and x86 immediate encoding.

## Integration Points
Integrates expression folding with backend size and signedness decisions.

## Risks
Risk is incorrect two’s-complement handling for `~` or special-casing `-0` incorrectly.

## Test/Build Signals
Signal is successful assembly with expected immediate byte values.
