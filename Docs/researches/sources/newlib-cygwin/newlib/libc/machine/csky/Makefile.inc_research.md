# Research: sources/newlib-cygwin/newlib/libc/machine/csky/Makefile.inc

## Purpose
Adds C-SKY `setjmp.S` to the libc archive source list.

## Important APIs/Data Structures
The make API is `libc_a_SOURCES += %D%/setjmp.S`.

## Control Flow
No runtime flow; build metadata only.

## Dependencies
Depends on newlib make fragment inclusion and `%D%` expansion.

## Integration Points
Integrates C-SKY setjmp/longjmp into target libc builds.

## Risks
Missing or stale entry would leave the target without nonlocal jump support.

## Test/Build Signals
A C-SKY build should assemble `setjmp.S`.
