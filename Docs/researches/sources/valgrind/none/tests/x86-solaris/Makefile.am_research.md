# Research: sources/valgrind/none/tests/x86-solaris/Makefile.am

## Purpose
Defines the Automake harness for 32-bit x86 Solaris none-tests.

## Important APIs/Data Structures
`dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_*FLAGS`, and per-target `coredump_single_thread_CFLAGS` are central.

## Control Flow
The makefile includes common rules, distributes mdb post-process scripts and expected outputs, builds CET/NOP, coredump, SSE coredump, and syscall tests, and applies 32-bit/SSE flags.

## Dependencies
Depends on `Makefile.tool-tests.am`, Solaris x86 toolchain support, mdb scripts, and configured warning/ISA flags.

## Integration Points
Integrates Solaris x86 coredump and syscall-instruction regressions into the Valgrind test suite.

## Risks
Coredump tests require post commands and expected files to stay aligned. Missing mdb or 32-bit support will break this subdirectory.

## Test/Build Signals
Build signal is creation of the four check programs and distribution of coredump post scripts.
