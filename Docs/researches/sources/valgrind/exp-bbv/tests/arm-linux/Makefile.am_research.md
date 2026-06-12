# Research: sources/valgrind/exp-bbv/tests/arm-linux/Makefile.am

## Purpose
This Automake file builds the ARM Linux exp-bbv assembly tests. It provides platform-specific `million` and `ll` programs and their expected-output metadata.

## Important APIs/data structures
`check_PROGRAMS` contains `million` and `ll`, with corresponding `million_SOURCES` and `ll_SOURCES`. `EXTRA_DIST` lists expected stderr/stdout/post files and `.vgtest` descriptors. `dist_noinst_SCRIPTS` distributes the local `filter_stderr` wrapper.

## Control flow
The file includes `Makefile.tool-tests.am`, sets freestanding assembler flags plus an assembler include path to the shared exp-bbv test directory, and links without startup files or default libraries.

## Dependencies
It depends on ARM Linux assembler/linker support, Valgrind's tool-test build rules, and shared include assets from `exp-bbv/tests`. It does not use libc startup.

## Integration points
This file is included from the parent tests `SUBDIRS` only when `VGCONF_PLATFORMS_INCLUDE_ARM_LINUX` is active. It gives ARM coverage analogous to the amd64 baseline tests.

## Risks
Freestanding ARM assembly is sensitive to ABI, linker defaults, and available assembler features. Because only two tests are built, ARM coverage for exp-bbv special x86 cases such as `rep` and `fldcw` is naturally absent.

## Test/build signals
Successful `make check` builds `million` and `ll` and compares their exp-bbv output against the listed expected files. Failures typically indicate assembler incompatibility, missing shared includes, or changed BBV output.
