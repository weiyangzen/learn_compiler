# Research: sources/yasm/modules/objfmts/coff/Makefile.inc

## Purpose
Provides Autotools build integration for the COFF object-format implementation, generated Win64 macro sources, and COFF tests.

## Important APIs/Data Structures
Uses Automake variables `libyasm_a_SOURCES`, `YASM_MODULES`, `BUILT_SOURCES`, `CLEANFILES`, `EXTRA_DIST`, and an explicit generated-source rule using `genmacro`.

## Control Flow
Adds COFF C and header files to the library, registers `objfmt_coff`, defines generation rules for `win64-nasm.c` and `win64-gas.c`, distributes macro files, and includes the tests make fragment.

## Dependencies
Depends on `genmacro`, `win64-nasm.mac`, `win64-gas.mac`, `coff-objfmt.c`, `coff-objfmt.h`, `win64-except.c`, and `tests/Makefile.inc`.

## Integration Points
Included by the main Automake build, and it pulls in COFF regression tests.

## Risks
Generated C files are included by `coff-objfmt.c`; stale or missing generation rules break clean builds.

## Test/Build Signals
Successful `make` should generate both macro C files and build libyasm; `make check` should include `coff_test.sh`.
