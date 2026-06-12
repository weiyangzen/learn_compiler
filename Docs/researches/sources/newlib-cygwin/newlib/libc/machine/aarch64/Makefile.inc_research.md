# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/Makefile.inc

## Purpose
registers the `aarch64` machine-specific sources for the newlib libc archive.

## Important APIs/Data Structures
This build fragment contributes source files rather than runtime APIs. Listed sources observed: `%D%/memchr-stub.c`, `%D%/memchr.S`, `%D%/memcmp-stub.c`, `%D%/memcmp.S`, `%D%/memcpy-stub.c`, `%D%/memcpy.S`, `%D%/memmove.c`, `%D%/memrchr-stub.c`, `%D%/memrchr.S`, `%D%/memset-stub.c`, `%D%/memset.S`, `%D%/rawmemchr.S`, `%D%/rawmemchr-stub.c`, `%D%/setjmp.S`, `%D%/stpcpy-stub.c`, `%D%/stpcpy.S`, `%D%/strchr-stub.c`, `%D%/strchr.S`, `%D%/strchrnul-stub.c`, `%D%/strchrnul.S`, and 12 more.

## Control Flow
Control flow is build-time source selection through the parent machine `Makefile.inc`; once this fragment is included, each listed source is appended to `libc_a_SOURCES`.

## Dependencies
Depends on `%D%` expansion, `libc_a_SOURCES`, the parent architecture conditional, and assembler/compiler support for the listed architecture-specific files.

## Integration Points
This file integrates `aarch64` optimized assembly, C fallbacks, and runtime hooks with the common libc archive build.

## Risks
Missing a source can cause unresolved symbols; including mutually exclusive variants incorrectly can cause duplicate symbols or build failures for size/speed configuration combinations.

## Test/Build Signals
A successful `aarch64` libc build is the main signal, plus link tests that exercise every symbol contributed by the listed files. Source count observed in this fragment: 32.
