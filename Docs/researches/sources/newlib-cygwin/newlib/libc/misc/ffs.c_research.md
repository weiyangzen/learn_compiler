# Research: sources/newlib-cygwin/newlib/libc/misc/ffs.c

## Purpose
`ffs.c` implements `ffs`, which returns the one-based index of the least significant set bit in an integer or zero when the input is zero.

## Important APIs/data structures
The public API is `int ffs(int i)`, declared by `<strings.h>`. The implementation delegates directly to the compiler builtin `__builtin_ffs(i)`.

## Control flow
There is no explicit branching in the source. Runtime behavior is provided by the compiler builtin, which may inline a target instruction or emit helper code.

## Dependencies
The file includes `<strings.h>` for the public declaration and depends on a compiler that supports `__builtin_ffs`, such as GCC-compatible compilers used by Newlib target builds.

## Integration points
`misc/Makefile.inc` includes this file in libc and adds its documentation definition to chewout generation. Applications use it through the BSD/POSIX-ish `<strings.h>` interface.

## Risks
The function is not ANSI C, so portability depends on platforms exposing `<strings.h>`. Compiler builtin semantics must match the documented Newlib behavior exactly, especially returning zero for input zero and one-based bit numbering.

## Test/build signals
Tests should cover zero, positive odd values, powers of two, multiple-bit values, and negative values. Build signals include successful compilation with the configured compiler for every Newlib target.
