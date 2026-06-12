# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/strcmp.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xtensa/strcmp.S` implements the Xtensa assembly `strcmp` routine with Xtensa ABI and instruction-set assumptions.

## Important APIs and Data Structures

- Primary public symbols or entry points: `strcmp`.
- Assembly or exported labels detected: `.Laligned`, `.Laligned_done`, `.Ldiff0`, `.Ldiff1`, `.Ldiff2`, `.Ldiff3`, `.Leq`, `.Lfirstword`, `.Lfirstword2`, `.Lnextbyte`, `.Lnextword`, `.Lnextword2`.
- Important macros: `MASK4`.
- Direct includes: `xtensa-asm.h`.

## Control Flow

The comparison path shuffles both potentially unaligned strings into aligned 16-byte vectors, repeats until a difference, NUL, or count limit appears, then uses gathered greater-than/less-than masks to return the first byte's ordering.

## Dependencies

The file depends on direct includes `xtensa-asm.h`; Xtensa ABI, optional register windows, and `xtensa-asm.h` assembler helpers.

## Integration Points

This file contributes to the Xtensa machine libc support and is consumed by the machine build or assembly sources.

## Risks

Unaligned pointer handling, vector gather bit positions, and final partial-vector masks are easy to break and can produce off-by-one NUL handling defects.

## Test and Build Signals

Source size signal: 353 lines. string tests should cover unaligned starts, empty strings, early NULs, 15/16/17-byte boundaries, and differing byte positions; Xtensa builds should assemble under windowed/call0-relevant configurations and run string/memory ABI tests.
