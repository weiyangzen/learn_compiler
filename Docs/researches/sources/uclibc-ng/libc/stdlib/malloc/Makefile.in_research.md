# Research: sources/uclibc-ng/libc/stdlib/malloc/Makefile.in

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/Makefile.in` selects source objects and debug flags for the compact malloc implementation.

## Important APIs and Data Structures

Important variables include `CSRC-y`, `CSRC-$(UCLIBC_MALLOC_DEBUGGING)`, `STDLIB_MALLOC_SRC`, `STDLIB_MALLOC_OBJ`, `libc-$(MALLOC)`, `CFLAGS`, `and CLEAN_libc/stdlib/malloc`.

## Control Flow

The make logic lists core allocator C files, conditionally adds debug sources, adds debug preprocessor flags, maps sources to build objects, and appends them to libc when `MALLOC` is selected.

## Dependencies

It depends on configuration symbols `MALLOC`, `UCLIBC_MALLOC_DEBUGGING`, `and UCLIBC_UCLINUX_BROKEN_MUNMAP`, plus top-level source/build directory variables.

## Integration Points

It integrates allocator sources with libc builds and records dependencies on `malloc.h`, `heap.h`, and generated uClibc config headers.

## Risks

Risks include stale object lists when allocator files are added, missing debug flags, and config changes not invalidating objects.

## Test and Build Signals

Signals are allocator object lists in build output, debug builds compiling `malloc_debug.c`/`heap_debug.c`, and clean target removal of object files.
