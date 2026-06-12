# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/Makefile.inc

## Purpose
Adds FT32 machine-specific `setjmp`, memory, and string assembly routines to libc.

## Important APIs/Data Structures
Extends `libc_a_SOURCES` with `setjmp.S`, `strlen.S`, `memcpy.S`, `strcmp.S`, `memset.S`, and `strcpy.S`.

## Control Flow
No runtime flow; build metadata only.

## Dependencies
Depends on `%D%` make expansion and FT32 assembler support.

## Integration Points
Integrates FT32 optimized libc primitives into the target archive.

## Risks
The listed `stpcmp.S` is not included here, so any intended symbol from that file would not build through this fragment. Stale entries can omit or duplicate routines.

## Test/Build Signals
FT32 build should compile the listed six sources and expose the expected libc symbols.
