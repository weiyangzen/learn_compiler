# Research: sources/newlib-cygwin/newlib/libc/machine/sparc/Makefile.inc

## Purpose
Adds SPARC machine-specific libc sources to the newlib build, currently covering context save/restore, SPARC floating-point environment support, and SPARClet helper instructions.

## Important APIs/Data Structures
The important build data is `libc_a_SOURCES`, listing `scan.c`, `shuffle.c`, `setjmp.S`. It has no runtime API of its own.

## Control Flow
Automake includes this fragment, appends each `%D%/...` source to the libc archive source list, and lets the surrounding newlib build rules compile the C and assembly files for SPARC targets.

## Dependencies
Depends on newlib's machine build inclusion convention, automake variable expansion for `%D%`, and the listed local source files.

## Integration Points
Integrates the SPARC machine directory with the common libc archive so generic libc calls resolve to these machine implementations when building a SPARC multilib.

## Risks
A missing source, stale `%D%` path, or omitted machine file would silently change which generic fallback or machine symbol is linked.

## Test/Build Signals
Build signals are generated Makefile fragments that include these entries and a successful SPARC libc archive build.
