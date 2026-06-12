# Research: sources/valgrind/gdbserver_tests/Makefile.am

## Purpose
Automake manifest for Valgrind gdbserver/vgdb regression tests.

## Important APIs/Data Structures
Defines optional Solaris subdir traversal, distributed helper scripts, generated filter scripts, a large `EXTRA_DIST` set of `.vgtest`, `.gdb`, and expected output files, and `check_PROGRAMS` for C fixtures. It conditionally builds `main_pic` outside FreeBSD with PIE flags.

## Control Flow
Shared tool-test make rules are included, scripts and expected artifacts are registered for distribution, fixture binaries are built for `make check`, and platform conditionals decide whether Solaris tests and `main_pic` participate.

## Dependencies
Depends on Valgrind automake infrastructure, pthread linkage via `LDADD = -lpthread`, configured compiler flags such as `AM_FLAG_M3264_PRI`, and platform conditionals from configure.

## Integration Points
This file is the hub connecting gdbserver test programs, invoker/filter scripts, GDB command scripts, vgtest definitions, and expected outputs.

## Risks
The duplicated `mcmain_pic` entries are harmless but noisy. Incorrect platform conditionals or missing expected files can break distcheck or cause tests to run where GDB/platform support is insufficient.

## Test/Build Signals
Healthy signals are successful fixture compilation, correct generation/availability of filter scripts, and passing vgtest comparisons across supported platforms.
