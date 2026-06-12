# Research: sources/valgrind/none/tests/mips32/MemCpyTest.c

## Purpose
This file is a small inline-assembly memory-copy regression test. It copies 100 32-bit words from `mem1` to `mem2` with explicit MIPS load/store and branch instructions, then prints the copied contents.

## Important APIs/Data Structures
- `mem1[]` is a fixed 100-word source buffer of pointer-like and sentinel values.
- `mem2[100]` is the destination buffer zeroed before the assembly copy loop.
- The inline assembly uses `$s0`, `$a2`, `$v0`, `$a1`, `$v1`, `lw`, `sw`, `addu`, `addiu`, and `bne`.

## Control Flow
`main` clears `mem2`, enters an assembly loop with `$v0` as a byte offset, copies one word per iteration, and loops until `$v0` reaches `0x190` bytes. After the copy, C code prints four words per line from `mem2`.

## Dependencies
The test depends on `<stdio.h>`, GCC inline assembly, MIPS integer registers, and standard 32-bit word load/store semantics. It assumes `mem1` and `mem2` are naturally aligned for `lw` and `sw`.

## Integration Points
`Makefile.am` lists `MemCpyTest` in `check_PROGRAMS` and distributes `MemCpyTest.vgtest` plus `MemCpyTest.stdout.exp`. The test validates Valgrind's handling of a simple hand-written copy loop, including branch translation and memory effects.

## Risks
The loop length is hard-coded as `0x190`, so it must stay consistent with the 100-word buffers. Register clobbers must remain accurate because the assembly writes callee-saved and argument registers. The unused output operand exists only to satisfy inline-assembly constraints and can confuse maintainers.

## Test/Build Signals
The expected signal is a stdout listing equal to the source data in 25 four-word rows. Build failures indicate assembler or constraint issues; runtime mismatches indicate load/store, branch, or memory-ordering problems in the translated execution.
