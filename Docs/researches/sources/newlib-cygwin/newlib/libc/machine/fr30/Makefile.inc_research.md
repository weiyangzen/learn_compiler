# Research: sources/newlib-cygwin/newlib/libc/machine/fr30/Makefile.inc

## Purpose
Adds FR30 `setjmp.S` to the libc archive source list.

## Important APIs/Data Structures
Uses `libc_a_SOURCES += %D%/setjmp.S`.

## Control Flow
No runtime flow; build metadata only.

## Dependencies
Depends on parent make infrastructure and FR30 assembler source.

## Integration Points
Integrates FR30 setjmp/longjmp implementation into libc.

## Risks
Missing entry would leave unresolved nonlocal jump symbols.

## Test/Build Signals
FR30 libc build should assemble `setjmp.S`.
