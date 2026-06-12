# Research: sources/newlib-cygwin/newlib/libc/machine/frv/Makefile.inc

## Purpose
Adds FR-V `setjmp.S` to libc sources.

## Important APIs/Data Structures
Uses `libc_a_SOURCES += %D%/setjmp.S`.

## Control Flow
No runtime flow.

## Dependencies
Depends on make fragment expansion and the FR-V assembly file.

## Integration Points
Integrates FR-V nonlocal jump support into libc.

## Risks
Omission breaks setjmp/longjmp on FR-V.

## Test/Build Signals
FR-V target build should assemble this file.
