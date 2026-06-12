# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/Makefile

## Purpose

Top-level makefile fragment for building the Xtensa Linux sysdeps directory in uClibc-ng.

## Important APIs/Data Structures

Defines `top_srcdir` and `top_builddir`, has an `all: objs` target, and includes `Rules.mak`, local `Makefile.arch`, and the global `Makerules`.

## Control Flow

Make evaluates global rules first, imports the architecture object lists from `Makefile.arch`, then lets `Makerules` materialize the `objs` target.

## Dependencies

Depends on the uClibc-ng build system files relative to the sysdeps directory. It does not include source code directly.

## Integration Points

This is the entry point that connects Xtensa-specific syscall/context/startup sources to the broader libc object build.

## Risks

Incorrect relative paths or include order can silently omit Xtensa objects or use stale global rules. Since the file is small, most regressions appear as missing-object link failures.

## Test/Build Signals

Build signal is `make` entering this directory and producing the object list from `Makefile.arch`; failures usually appear as missing `Rules.mak`, `Makerules`, or unresolved Xtensa symbols.
