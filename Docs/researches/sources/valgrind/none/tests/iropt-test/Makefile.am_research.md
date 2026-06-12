# Research: sources/valgrind/none/tests/iropt-test/Makefile.am

## Purpose
Automake fragment for the VEX IR optimization test driver, building normal and secure-platform variants and distributing generated irop tables.

## Important APIs/Data Structures
This file exposes Automake variables and targets rather than C APIs. Key variables include `EXTRA_DIST`, `dist_noinst_SCRIPTS`, `noinst_PROGRAMS`, `iropt_test_SOURCES`, `iropt_test_CFLAGS`, `iropt_test_LDFLAGS`, `iropt_test_sec_SOURCES`, `iropt_test_sec_CFLAGS`, `iropt_test_sec_LDFLAGS`. It includes `$(top_srcdir)/Makefile.tool-tests.am` or related shared rules to inherit Valgrind test-suite behavior.

## Control Flow
Automake reads this fragment, expands distributed scripts and expected-output assets, then builds the declared check programs for the platform-specific none-test directory. Per-target flags refine warning handling, threading, or source selection before the normal test harness runs `.vgtest` files.

## Dependencies
Dependencies are the top-level Valgrind Automake infrastructure, listed `.vgtest` files, expected-output files, filter scripts, platform C/C++ compilers, and any per-test system headers or libraries implied by the registered programs.

## Integration Points
Integration happens through `make check` and the Valgrind regression harness: this file is the authoritative platform manifest for the tests it lists and links source files to expected outputs and filters.

## Risks
The main risks are stale `EXTRA_DIST` entries, missing expected-output files, platform-only flags that do not exist on a target host, or a test binary omitted from `check_PROGRAMS` so it silently stops running.

## Test/Build Signals
Build signals are Automake generation success and successful compilation of all declared check programs. Test signals are stable `.vgtest` execution, matching `.stdout.exp`/`.stderr.exp` files, and correct filter-script normalization.
