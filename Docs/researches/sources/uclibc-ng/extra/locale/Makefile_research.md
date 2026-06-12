# Research: sources/uclibc-ng/extra/locale/Makefile

## Purpose
This makefile is the entry point for building the locale subdirectory in the uClibc tree. It establishes source/build roots and includes the shared build rules plus `Makefile.in`, where the actual locale generation pipeline is defined.

## Important APIs/Data Structures
The important variables are `top_srcdir=../../` and `top_builddir=$(if $(O),$(O),../../)/`. The default target is `all: objs`. There are no C APIs or local data structures in this file; it is build orchestration glue.

## Control Flow
Make starts at `all`, includes `Rules.mak`, includes the local `Makefile.in`, then includes `Makerules`. Those included files provide common variables, compiler commands, object rules, generated-header rules, and clean targets.

## Dependencies
This file depends on `$(top_srcdir)Rules.mak`, `Makefile.in`, `and $(top_srcdir)Makerules. It also depends on the build system convention that O` optionally redirects generated output to a separate build tree.

## Integration Points
It integrates the locale generator rules into the wider uClibc build. Invocations in `extra/locale` rely on this file to bring in the same compiler flags, host compiler macros, object naming, and clean semantics as the rest of the build.

## Risks
The file is small but sensitive to relative path assumptions. Incorrect `top_srcdir` or `top_builddir` values would send generated locale files to the wrong tree, especially in out-of-tree builds using `O=`.

## Test/Build Signals
Signals are make successfully loading `Rules.mak`, `Makefile.in`, `and Makerules`, `then resolving objs and generated locale targets. Out-of-tree builds should place outputs under $(O)/extra/locale while still reading sources from ../../extra/locale`.
