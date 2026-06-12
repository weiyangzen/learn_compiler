# Research: sources/newlib-cygwin/newlib/libc/machine/amdgcn/Makefile.inc

## Purpose
registers the `amdgcn` machine-specific sources for the newlib libc archive.

## Important APIs/Data Structures
This build fragment contributes source files rather than runtime APIs. Listed sources observed: `%D%/_exit.c`, `%D%/abort.c`, `%D%/atexit.c`, `%D%/mlock.c`, `%D%/getreent.c`, `%D%/signal.c`.

## Control Flow
Control flow is build-time source selection through the parent machine `Makefile.inc`; once this fragment is included, each listed source is appended to `libc_a_SOURCES`.

## Dependencies
Depends on `%D%` expansion, `libc_a_SOURCES`, the parent architecture conditional, and assembler/compiler support for the listed architecture-specific files.

## Integration Points
This file integrates `amdgcn` optimized assembly, C fallbacks, and runtime hooks with the common libc archive build.

## Risks
Missing a source can cause unresolved symbols; including mutually exclusive variants incorrectly can cause duplicate symbols or build failures for size/speed configuration combinations.

## Test/Build Signals
A successful `amdgcn` libc build is the main signal, plus link tests that exercise every symbol contributed by the listed files. Source count observed in this fragment: 6.
