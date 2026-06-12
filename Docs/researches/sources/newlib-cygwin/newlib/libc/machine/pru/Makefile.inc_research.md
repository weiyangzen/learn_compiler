# Research: sources/newlib-cygwin/newlib/libc/machine/pru/Makefile.inc

## Purpose
Adds the PRU machine `setjmp.s` source to the libc archive build.

## Important APIs/Data Structures
The only API/data item is the `libc_a_SOURCES += %D%/setjmp.s` build-list entry.

## Control Flow
No runtime control flow; automake include expansion contributes the assembly source for this machine directory.

## Dependencies
Depends on the surrounding build system recognizing `%D%` as the current machine directory.

## Integration Points
Integrates PRU `setjmp`/`longjmp` assembly into libc for PRU targets.

## Risks
Risk is omission or duplication of the source in generated build files.

## Test/Build Signals
Build signal is that PRU libc compiles and archives `setjmp.s`; link tests should resolve `setjmp` and `longjmp`.
