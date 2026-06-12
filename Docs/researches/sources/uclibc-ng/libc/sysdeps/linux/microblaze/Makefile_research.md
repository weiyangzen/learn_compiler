# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/Makefile

## Purpose

This top-level microblaze sysdeps makefile connects the architecture directory to the common uClibc build system.

## Important APIs and Data Structures

Important variables are `top_srcdir`, `top_builddir`, `the all: objs target`, `and includes of Rules.mak`, `Makefile.arch`, `and Makerules`.

## Control Flow

Make reads path variables, includes global rules, imports the architecture-specific source list from `Makefile.arch`, and finally lets `Makerules` build the selected objects.

## Dependencies

It depends on the relative directory layout of `libc/sysdeps/linux`, the generated top build directory, and the shared uClibc make fragments.

## Integration Points

It is the entry point for building the microblaze Linux sysdeps subset from the common libc build.

## Risks

Incorrect relative paths or include order can break all architecture objects. The file intentionally has no per-source logic; that belongs in `Makefile.arch`.

## Test/Build Signals

Build signals are successful `objs` target evaluation and inclusion of the microblaze source lists during a target build.
