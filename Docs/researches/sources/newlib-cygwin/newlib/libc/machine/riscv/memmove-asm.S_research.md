# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memmove-asm.S

## Purpose
Implements RISC-V assembly `memmove` for size-optimized and vector configurations.

## Important APIs/Data Structures
Exports `memmove`. Uses byte loops in size mode and vector byte copy loops in vector mode with forward/backward branches.

## Control Flow
The routine returns immediately for zero length or identical pointers. It detects destructive overlap and copies backward from the end; otherwise it copies forward, optionally aligning the active destination end/start before vector chunk loops.

## Dependencies
Depends on vector feature macros, `__riscv_misaligned_fast`, optimization macros, and assembler vector support.

## Integration Points
Works with `memmove.c`, which supplies a scalar C implementation for non-vector speed builds.

## Risks
Risks are overlap boundary conditions, backward vector chunk ordering, and alignment adjustments that must not skip bytes.

## Test/Build Signals
Tests should cover all overlap shapes, equal pointers, zero length, unaligned regions, and large multi-chunk moves.
