# Research: sources/newlib-cygwin/newlib/libc/machine/sh/Makefile.inc

## Purpose
Adds SuperH machine-specific libc assembly sources to the newlib build.

## Important APIs/data structures
Appends `memcpy.S`, `memset.S`, `setjmp.S`, `strcpy.S`, `strlen.S`, and `strcmp.S` to `libc_a_SOURCES`, with `strncpy.S` added only under `SH64`.

## Control flow
No runtime flow. The `if SH64` automake conditional controls inclusion of the SH64-only `strncpy.S`.

## Dependencies
Depends on automake conditional `SH64`, set by `acinclude.m4`.

## Integration points
Build entry for SH optimized routines and the conditional SH64 source.

## Risks
If configure does not set `SH64` correctly, SH64 may miss `strncpy.S` or non-SH64 may attempt to build it.

## Test/build signals
Build SH and SH64 configurations and confirm the intended source set appears in libc.
