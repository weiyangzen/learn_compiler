# Research: sources/uclibc-ng/libc/unistd/Makefile.in

## Purpose

Selects which `libc/unistd` C sources are built for the current uClibc configuration.

## Important APIs/Data Structures

Defines `CSRC-y`, `OMIT-y`, `UNISTD_SRC`, `UNISTD_OBJ`, and clean rules. It omits multi-source `exec.c`, omits `__exec_alloc.c` on MMU builds, and switches between GNU and SUSv3 getopt/getsubopt implementations.

## Control Flow

Make wildcards all `.c` files, applies config-conditioned omissions, maps remaining names to output objects, and adds them to `libc-y`.

## Dependencies

Depends on `ARCH_USE_MMU`, `UCLIBC_SUSV3_LEGACY`, `UCLIBC_HAS_GNU_GETOPT`, `UCLIBC_HAS_GETOPT_LONG`, and `UCLIBC_HAS_GNU_GETSUBOPT`.

## Integration Points

Integrated with libc configuration so public APIs match selected feature sets and avoid duplicate exec/getopt objects.

## Risks

Wrong omission logic can compile mutually exclusive implementations together or drop required compatibility functions.

## Test/Build Signals

Build signals are config-matrix builds for GNU/SUS getopt, MMU/no-MMU, and legacy unistd options.
