# Research: sources/newlib-cygwin/newlib/libc/stdlib/Makefile.inc

## Purpose
`stdlib/Makefile.inc` enumerates newlib stdlib sources, optional long-double and EL/IX sources, malloc implementation variants, documentation chewout files, and the stdlib manual chapter.

## Important APIs/Data Structures
The important build variables are `libc_a_SOURCES`, `%C%_ELIX_2_SOURCES`, `%C%_ELIX_3_SOURCES`, `%C%_ELIX_4_SOURCES`, `%C%_ELIX_SOURCES`, `LIBC_CHEWOUT_FILES`, `LIBC_CHAPTERS`, and malloc selector variables such as `MALLOCR`, `CALLOCR`, and `FREER`.

## Control Flow
The file first adds core stdlib sources, conditionally adds long-double conversion sources, selects nano or regular malloc object names based on `NEWLIB_NANO_MALLOC`, appends additional random, conversion, C++ finalization, and long-long sources, computes EL/IX source sets from the configured level, then adds documentation output files and `stdlib.tex`.

## Dependencies
It depends on automake conditionals `HAVE_LONG_DOUBLE`, `NEWLIB_NANO_MALLOC`, and `ELIX_LEVEL_1` through `ELIX_LEVEL_4`, plus the stdlib source files listed in this directory.

## Integration Points
This is the build integration layer for the stdlib subset, including the source files in this work item. It decides whether APIs such as `a64l` and `btowc` are built based on EL/IX level and whether malloc wrappers include nano or regular allocator bodies.

## Risks
Build/API mismatches can occur if headers expose functions gated out by EL/IX settings. Malloc variant variables must stay synchronized with wrapper files that include `_mallocr.c` or `nano-mallocr.c`. Documentation lists can diverge from compiled sources.

## Test/Build Signals
Build signals are correct `libc.a` object composition for the selected EL/IX, long-double, and nano-malloc configuration, and successful generation of listed `.def` files and `stdlib.tex`.
