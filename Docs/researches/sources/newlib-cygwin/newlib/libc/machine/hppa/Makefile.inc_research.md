# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/Makefile.inc

## Purpose
Adds HPPA memory, string, and setjmp assembly sources to libc.

## Important APIs/Data Structures
Extends `libc_a_SOURCES` with HPPA implementations for `memchr`, `memcmp`, `memcpy`, `memset`, `setjmp`, `strcat`, and additional string routines not all listed in this work item.

## Control Flow
No runtime flow; build metadata only.

## Dependencies
Depends on newlib make processing, `%D%` expansion, and all listed HPPA source files.

## Integration Points
Integrates HPPA optimized libc primitives into the target archive.

## Risks
This work item lists only a subset of files named in the make fragment; changing the fragment without considering the full directory can break unresearched sources.

## Test/Build Signals
HPPA builds should assemble every listed source and expose one definition per libc primitive.
