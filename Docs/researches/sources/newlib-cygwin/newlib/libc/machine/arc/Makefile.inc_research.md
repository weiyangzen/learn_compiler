# Research: sources/newlib-cygwin/newlib/libc/machine/arc/Makefile.inc

## Purpose
registers the `arc` machine-specific sources for the newlib libc archive.

## Important APIs/Data Structures
This build fragment contributes source files rather than runtime APIs. Listed sources observed: `%D%/memcmp.S`, `%D%/memcmp-bs-norm.S`, `%D%/memcmp-stub.c`, `%D%/memcpy.S`, `%D%/memcpy-archs.S`, `%D%/memcpy-bs.S`, `%D%/memcpy-stub.c`, `%D%/memset.S`, `%D%/memset-archs.S`, `%D%/memset-bs.S`, `%D%/memset-stub.c`, `%D%/setjmp.S`, `%D%/strchr.S`, `%D%/strchr-bs.S`, `%D%/strchr-bs-norm.S`, `%D%/strchr-stub.c`, `%D%/strcmp.S`, `%D%/strcmp-archs.S`, `%D%/strcmp-stub.c`, `%D%/strcpy.S`, and 6 more.

## Control Flow
Control flow is build-time source selection through the parent machine `Makefile.inc`; once this fragment is included, each listed source is appended to `libc_a_SOURCES`.

## Dependencies
Depends on `%D%` expansion, `libc_a_SOURCES`, the parent architecture conditional, and assembler/compiler support for the listed architecture-specific files.

## Integration Points
This file integrates `arc` optimized assembly, C fallbacks, and runtime hooks with the common libc archive build.

## Risks
Missing a source can cause unresolved symbols; including mutually exclusive variants incorrectly can cause duplicate symbols or build failures for size/speed configuration combinations.

## Test/Build Signals
A successful `arc` libc build is the main signal, plus link tests that exercise every symbol contributed by the listed files. Source count observed in this fragment: 26.
