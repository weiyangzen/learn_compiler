# Research: sources/uclibc-ng/libc/stdio/clearerr_unlocked.c

## Purpose
Selector file that builds the unlocked `clearerr_unlocked` implementation.

## Important APIs/Data Structures
Defines `__DO_UNLOCKED` and includes `clearerr.c`, causing that source to emit the unlocked symbol and no-thread alias.

## Control Flow
The only local control flow is compile-time selection; runtime behavior is in `clearerr.c`.

## Dependencies
Depends on `clearerr.c` and `_stdio.h` through the include.

## Integration Points
Part of the pattern used for unlocked stdio APIs in this directory.

## Risks
If omitted from the object list, `clearerr_unlocked` is missing; if compiled with wrong macros, duplicate `clearerr` symbols can appear.

## Test/Build Signals
Build signal is exported `clearerr_unlocked`; runtime tests are the same flag-clearing cases as `clearerr.c`.
