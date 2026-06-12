# Research: sources/nasm/asm/segalloc.c

## Purpose
Provides a simple monotonically increasing allocator for NASM segment identifiers.

## Important APIs/data structures
Exports `seg_alloc(void)`. Internal state is the static `int32_t next_seg`, initialized to `2`; each allocation returns the current value and increments by two.

## Control flow
There is one straight-line path: copy `next_seg`, add two to the global counter, and return the copied segment number.

## Dependencies
Includes `compiler.h`, `nasm.h`, `nasmlib.h`, and `insns.h`, mostly for project-wide types and declarations expected in assembler support modules.

## Integration points
Assembler code uses segment IDs for section/segment bookkeeping. The even-number stepping matters because other NASM expression encodings can use adjacent or sentinel values.

## Risks
The allocator has no reset or overflow guard in this file. Long-running or repeated assembler contexts must ensure process-level lifecycle is appropriate.

## Test/build signals
Builds with the assembler core. Unit-style checks can verify initial value `2`, even increments, and uniqueness across successive calls.
