# Research: sources/newlib-cygwin/newlib/libc/machine/bfin/Makefile.inc

## Purpose
Adds Blackfin machine-specific `setjmp.S` and `longjmp.S` to the libc archive source list.

## Important APIs/Data Structures
The only API surface is the automake-style `libc_a_SOURCES` augmentation using `%D%` for the current machine directory.

## Control Flow
There is no runtime control flow; the build include contributes the two assembly files to the archive.

## Dependencies
Depends on the parent newlib build system expanding `%D%` and collecting `libc_a_SOURCES`.

## Integration Points
Integrates the Blackfin nonlocal-jump implementation into libc builds for that target.

## Risks
If this list drifts from available files, Blackfin may miss `setjmp`/`longjmp` or fail to build.

## Test/Build Signals
Configure/build for Blackfin should show both assembly files compiled into `libc.a`.
