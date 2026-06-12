# Research: sources/valgrind/none/tests/x86-freebsd/Makefile.am

## Purpose
Defines the Automake harness for the 32-bit x86 FreeBSD none-test subset.

## Important APIs/Data Structures
`dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, and `AM_*FLAGS` are the important build variables.

## Control Flow
The makefile includes shared tool-test rules, distributes `bug445032.vgtest`, builds `bug445032`, and applies `@FLAG_M32@` to C, C++, and assembler flags.

## Dependencies
Depends on `Makefile.tool-tests.am` and a toolchain capable of 32-bit FreeBSD builds.

## Integration Points
Integrates the FreeBSD-specific regression into the common test suite.

## Risks
Unlike Linux, this makefile does not add MMX/SSE flags, so tests requiring those features must not be added without updating flags.

## Test/Build Signals
Build signal is creation of the `bug445032` check program and distribution of its harness file.
