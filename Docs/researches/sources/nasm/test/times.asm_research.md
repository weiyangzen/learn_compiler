# Research: sources/nasm/test/times.asm

## Purpose
TIMES directive regression for repeated complex instructions, forward/backward jumps, and BSS reservations.

## Important APIs/Data Structures
Uses BITS 64, TIMES around paddd and bswap, repeated jumps, labels, section .bss, resb.

## Control Flow
Emits repeated instructions, defines target label there, repeats backward jumps, then emits reservation repeats in BSS.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Instruction-length estimation under TIMES and branch relaxation can interact poorly, especially with forward jumps and optimization.

## Test/Build Signals
Successful assembly with stable output checks bug references BR 3392278 and BR 3392279.
