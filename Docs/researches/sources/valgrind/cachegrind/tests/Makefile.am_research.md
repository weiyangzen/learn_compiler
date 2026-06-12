# Research: sources/valgrind/cachegrind/tests/Makefile.am

## Purpose
This Automake file defines the Cachegrind test directory. It includes the common Valgrind tool-test rules, conditionally descends into the x86 subdirectory, lists nonbuilt test assets, and declares the small programs and shared object used by Cachegrind regression tests.

## Important APIs/Data Structures
The important build variables are `SUBDIRS`, `DIST_SUBDIRS`, `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, and per-target flags such as `dlclose_LDADD`, `myprint_so_LDFLAGS`, and `myprint_so_CFLAGS`. The file treats many `.vgtest`, `.exp`, `.cgout`, `.c`, and `.rs` files as distributed test data rather than normal compilation units.

## Control Flow
Automake processes the shared `Makefile.tool-tests.am`, adds `x86` when `VGCONF_ARCHS_INCLUDE_X86` is true, distributes all expected-output and annotation fixtures, then builds `chdir`, `clreq`, `clreq2`, `dlclose`, and `myprint.so` for test execution.

## Dependencies
It depends on top-level Valgrind test infrastructure, architecture/OS configuration variables, libdl on non-FreeBSD systems for `dlclose`, and Darwin-specific dynamic-library flags for `myprint.so`.

## Integration Points
The test runner consumes the listed `.vgtest` files and filters. Cachegrind annotation tests use distributed source snippets such as `test.c`, `a.c`, and Rust-named text fixtures as input to `cg_annotate` or diff/merge checks.

## Risks
The comment notes that `test.c` and `a.c` must not be treated as built programs. Platform-specific shared-library flags are sensitive to OS configuration, and missing entries in `EXTRA_DIST` can break out-of-tree or release tests.

## Test/Build Signals
Successful `make check` in this directory should build the declared test programs, distribute the scripts and fixtures, and run Cachegrind tests with normalized stderr filters.
