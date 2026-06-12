# Research: sources/newlib-cygwin/newlib/libc/reent/Makefile.inc

## Purpose
Lists the reentrant syscall wrapper sources, their EL/IX-level gating, documentation extraction files, and the reent chapter contribution to libc.

## Important APIs/Data Structures
`libc_a_SOURCES`, `%C%_ELIX_2_SOURCES`, `%C%_ELIX_3_SOURCES`, `HAVE_STDIO64_DIR`, `ELIX_LEVEL_*`, `LIBC_CHEWOUT_FILES`, and `LIBC_CHAPTERS`.

## Control Flow
Baseline wrappers are always added. Large-file wrappers are collected only when `HAVE_STDIO64_DIR` is true, `execr.c` is assigned to EL/IX level 3, and nested EL/IX conditionals decide which optional sets join `libc_a_SOURCES`.

## Dependencies
Autotools/newlib make fragment variables `%D%` and `%C%`, EL/IX configuration variables, and documentation chew generation.

## Integration Points
Controls which reentrant wrapper objects and `.def` documentation files enter libc builds.

## Risks
A source can compile correctly but be omitted if it is placed in the wrong EL/IX bucket. Documentation lists are separate from build lists and can drift.

## Test/Build Signals
Build signals are object inclusion under each EL/IX level and `HAVE_STDIO64_DIR`; documentation generation should find every listed `.def` input.
