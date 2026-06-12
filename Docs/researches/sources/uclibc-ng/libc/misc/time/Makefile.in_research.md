# Research: sources/uclibc-ng/libc/misc/time/Makefile.in

## Purpose

`Makefile.in` declares uClibc-ng time/date sources, including standalone files and many wrapper translation units that select branches from a shared time implementation.

## Important APIs and Data Structures

Important variables are `CSRC-y`, `feature-gated CSRC-$(UCLIBC_SUSV3_LEGACY)`, `CSRC-$(UCLIBC_HAS_FLOATS)`, `CSRC-$(UCLIBC_HAS_XLOCALE)`, `CSRC-$(UCLIBC_HAS_WCHAR)`, `MISC_TIME_DIR`, `MISC_TIME_OUT`, `MISC_TIME_OBJ`, `libc-y`, `and the clean target. The list includes adjtime.c`, `optional ftime.c`, `wrapper sources such as asctime.c`, `gmtime_r.c`, `mktime.c`, `strftime.c`, `strptime.c`, and xlocale/wchar variants.

## Control Flow

The build accumulates source names based on configuration flags, maps them to source and object paths, appends the objects to libc, and defines cleanup of `*.o` and `*.os` products.

## Dependencies

It depends on the top-level make framework and uClibc configuration variables for legacy APIs, floating-point support, xlocale, and wchar support.

## Integration Points

This file is the configuration integration point for time APIs, deciding which libc symbols are built for small or feature-rich configurations.

## Risks

Feature gates must match public headers. For example, enabling xlocale or wchar sources without the corresponding headers/runtime support would create build or ABI mismatches.

## Test/Build Signals

Build signals are object lists matching the selected feature configuration and successful clean removal of time directory object artifacts.
