# Research: sources/valgrind/none/tests/solaris/Makefile.am

## Purpose
Defines automake integration for Solaris-specific none tests, including signal, context, procfs, stack, resolver, spawn, and coredump-related programs and expected files.

## Important APIs/Data Structures
Declares `dist_noinst_SCRIPTS`, `EXTRA_DIST`, and `check_PROGRAMS`; sets compiler/linker flags for selected programs such as pthread, resolver, stack-overflow, and mapfile-based stack protection tests. Conditional blocks add reserve-sysstat address tests.

## Control Flow
Automake consumes this file to decide which Solaris tests to build and distribute. The file itself has no runtime control flow.

## Dependencies
Includes `$(top_srcdir)/Makefile.tool-tests.am` and relies on configure variables such as `SOLARIS_RESERVE_SYSSTAT_ADDR` and `AM_FLAG_M3264_PRI`.

## Integration Points
Connects Solaris-specific C tests in this directory to the broader Valgrind `make check` framework.

## Risks
Missing entries can break distribution or check runs. Conditional platform/linker flags are Solaris-specific and can fail on non-Solaris builders if guards are wrong.

## Test/Build Signals
Build signal is successful automake/configure processing and compilation of listed `check_PROGRAMS`; runtime signals come from the individual `.vgtest` files.
