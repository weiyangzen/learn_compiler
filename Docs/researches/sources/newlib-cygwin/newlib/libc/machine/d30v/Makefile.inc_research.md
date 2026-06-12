# Research: sources/newlib-cygwin/newlib/libc/machine/d30v/Makefile.inc

## Purpose
Adds D30V `setjmp.S` to the libc archive source list.

## Important APIs/Data Structures
Uses `libc_a_SOURCES += %D%/setjmp.S`.

## Control Flow
No runtime flow; build metadata only.

## Dependencies
Depends on newlib make processing and the D30V assembly file.

## Integration Points
Integrates D30V setjmp/longjmp into libc.

## Risks
Source-list drift causes missing nonlocal jump support or build failure.

## Test/Build Signals
D30V build should compile this assembly source.
