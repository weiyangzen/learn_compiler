# Research: sources/valgrind/none/tests/freebsd/Makefile.am

## Purpose
Automake fragment registering FreeBSD-specific none tests, shell scripts, filters, suppressions, expected outputs, and platform compiler/linker flags.

## Important APIs/Data Structures
This file exposes Automake variables and targets rather than C APIs. Key variables include `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `auxv_CFLAGS`, `osrel_CFLAGS`, `swapcontext_CFLAGS`, `hello_world_SOURCES`, `open_client_SOURCES`, `proc_pid_file_SOURCES`, `readlinkat_SOURCES`, and 4 more. It includes `$(top_srcdir)/Makefile.tool-tests.am` or related shared rules to inherit Valgrind test-suite behavior.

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
