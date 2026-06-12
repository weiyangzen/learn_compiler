# Research: sources/newlib-cygwin/newlib/libc/machine/z8k/Makefile.inc

## Purpose
`Makefile.inc` adds the Z8000-specific machine assembly implementations to Newlib's libc archive build.

## Important APIs/data structures
The file appends `%D%/setjmp.S`, `%D%/memset.S`, `%D%/memcpy.S`, `%D%/memmove.S`, and `%D%/memcmp.S` to `libc_a_SOURCES`. `%D%` is the make fragment's directory placeholder used by Newlib's build system.

## Control flow
There is no runtime control flow. Build-time behavior is a straight source-list append that makes these assembly files part of `libc.a` for the Z8K machine directory.

## Dependencies
The fragment depends on the parent Newlib automake/make include framework defining `libc_a_SOURCES` and `%D%`. It assumes the listed assembly files assemble for the configured Z8000 target.

## Integration points
This file is the build integration point between the Z8K machine directory and the broader Newlib libc build. It selects Z8K optimized or ABI-specific implementations instead of generic versions for memory and non-local jump primitives.

## Risks
Omitting a source here can leave the target with generic or missing symbols. Adding files in the wrong order or with incompatible symbols can create duplicate definitions. The fragment does not itself gate on `__Z8001__`; that split occurs inside the assembly sources.

## Test/build signals
A successful Z8K libc build should assemble each listed `.S` file and include `_setjmp`, `_longjmp`, `_memset`, `_memcpy`, `_memmove`, and `_memcmp` symbols in the archive. Link tests using standard memory routines and setjmp/longjmp should resolve against these machine objects.
