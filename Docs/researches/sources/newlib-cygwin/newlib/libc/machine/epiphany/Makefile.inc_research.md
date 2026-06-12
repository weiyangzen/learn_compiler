# Research: sources/newlib-cygwin/newlib/libc/machine/epiphany/Makefile.inc

## Purpose
Adds Epiphany `setjmp.S` to libc sources.

## Important APIs/Data Structures
Extends `libc_a_SOURCES` with `%D%/setjmp.S`.

## Control Flow
No runtime flow.

## Dependencies
Depends on newlib make expansion and Epiphany assembler support.

## Integration Points
Integrates Epiphany setjmp/longjmp into target libc.

## Risks
Stale build metadata would omit required symbols.

## Test/Build Signals
Epiphany target build should assemble `setjmp.S`.
