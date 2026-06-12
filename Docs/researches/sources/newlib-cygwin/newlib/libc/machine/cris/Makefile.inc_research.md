# Research: sources/newlib-cygwin/newlib/libc/machine/cris/Makefile.inc

## Purpose
Adds CRIS machine-specific libc sources and include paths to the build.

## Important APIs/Data Structures
Modifies `libc_a_SOURCES` with CRIS memory/string, constructor, and setjmp sources, and likely participates in machine include discovery through the directory layout.

## Control Flow
No runtime control flow; it is build metadata consumed during libc archive construction.

## Dependencies
Depends on parent newlib make infrastructure, `%D%` expansion, and the listed CRIS source files existing.

## Integration Points
Integrates CRIS overrides for memory routines, setjmp/longjmp, constructor/destructor hooks, and target system headers.

## Risks
Source-list drift can omit optimized CRIS implementations or reference removed files.

## Test/Build Signals
A CRIS configure/build should compile the listed machine files into `libc.a`.
