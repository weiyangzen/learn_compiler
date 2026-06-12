# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memmove.c

## Purpose
Implements scalar speed-oriented RISC-V `memmove` when vector/size assembly paths are not selected.

## Important APIs/Data Structures
Exports `memmove` with helpers for aligned detection, misaligned XLEN copy, unrolled aligned copy, and bytewise forward copy.

## Control Flow
It chooses backward copy for destructive overlap, forward copy for non-destructive overlap, and delegates to `memcpy` for non-overlap above a small threshold. Both forward and backward paths prefer aligned XLEN copies, use misaligned-source helpers when useful, and finish residual bytes bytewise.

## Dependencies
Includes `../../string/local.h`, `sys/asm.h`, `xlenint.h`, `limits.h`, `stddef.h`, and `string.h`.

## Integration Points
Complements `memmove-asm.S` and calls `memcpy` for non-overlapping larger transfers.

## Risks
Risks include exact overlap classification, backward-copy off-by-one errors, and unsafe word loads on strict-alignment systems.

## Test/Build Signals
Tests should cover every overlap relation, small lengths around `SZREG`, all alignments, and delegation-compatible non-overlap behavior.
