# Research: sources/newlib-cygwin/newlib/libc/machine/Makefile.inc

## Purpose
selects architecture-specific libc machine subdirectories according to build-time `HAVE_LIBC_MACHINE_*` conditionals.

## Important APIs/Data Structures
The file is a build dispatch table rather than a C API. Its important symbols are the many `HAVE_LIBC_MACHINE_*` conditionals and included per-architecture `Makefile.inc` fragments.

## Control Flow
Each conditional independently includes one architecture fragment, so the configured target decides which optimized machine sources join the libc build.

## Dependencies
Depends on the build system defining `%D%` and the target conditionals such as `HAVE_LIBC_MACHINE_AARCH64`, `HAVE_LIBC_MACHINE_AMDGCN`, and `HAVE_LIBC_MACHINE_ARC`.

## Integration Points
This is the parent integration point for the AArch64, AMDGCN, ARC, and other machine directories; the listed subfragments feed source files into `libc_a_SOURCES`.

## Risks
Incorrect conditionals can compile the wrong architecture implementation or omit required machine hooks, causing assembler failures, duplicate symbols, or missing optimized routines.

## Test/Build Signals
The primary signal is target-matrix configure/build coverage showing only the intended machine fragment is included for a target.
