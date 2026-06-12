# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/Makefile

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/metag/Makefile` is the top arch sysdeps makefile fragment for the `metag` port. It includes common uClibc build rules, the arch source list, and shared makerules. The file has 13 source lines and belongs to work item `group_007341`.

## Important APIs and Data Structures

The file directly includes or imports `include $(top_builddir)Rules.mak`, `include Makefile.arch`, `include $(top_srcdir)Makerules`.

## Control Flow

Make processes the file in declaration order: it includes `Rules.mak`, imports `Makefile.arch` for source lists, then includes `Makerules` to turn those lists into build targets.

## Dependencies

Direct dependencies are `include $(top_builddir)Rules.mak`, `include Makefile.arch`, `include $(top_srcdir)Makerules. It also depends on the metag Linux kernel ABI`, `the uClibc generic headers/rules that include this arch fragment`, `and the compiler/assembler understanding of metag` register names and calling conventions.

## Integration Points

This file integrates the `metag` sysdeps directory with the common uClibc build by including `Rules.mak`, local `Makefile.arch`, and `Makerules`.

## Risks

The main risk is architecture ABI drift between this file, the Linux kernel headers, and the generic uClibc code that assumes these definitions.

## Test and Build Signals

Build signal: configure uClibc for `metag` and compile the sysdeps directory so assembler syntax, include paths, and aliases are checked.
