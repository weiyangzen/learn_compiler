# Research: sources/valgrind/memcheck/tests/x86-linux/Makefile.am

## Purpose

`x86-linux/Makefile.am` defines automake metadata for x86 Linux-specific Memcheck tests, including scalar syscall tests, mapping tests, shared-memory tests, and an `int3` trap test.

## Important APIs/Data Structures

Important variables include `dist_noinst_SCRIPTS`, `noinst_HEADERS`, `EXTRA_DIST`, `check_PROGRAMS`, conditional `HAVE_OPENAT2` additions, global `AM_CFLAGS`/`AM_CXXFLAGS`/`AM_CCASFLAGS`, per-program warning suppressions, and `int3_x86_LDFLAGS`.

## Control Flow

The build includes shared tool-test infrastructure, distributes filters and expected files, builds fixed x86 programs plus optional `scalar_openat2`, applies 32-bit/MMX/SSE flags, suppresses intentional uninitialized warnings for scalar tests, and disables PIE for `int3-x86`.

## Dependencies

It depends on configure substitutions such as `@FLAG_M32@`, `$(FLAG_MMMX)`, `$(FLAG_MSSE)`, `@FLAG_W_NO_UNINITIALIZED@`, `@LDFLAG_NO_PIE@`, and `HAVE_OPENAT2`.

## Integration Points

It wires local sources such as `bug133694.c` and `int3-x86.c` into the Memcheck x86 Linux test suite and references other scalar/shm sources in the same directory that are outside this work item.

## Risks

PIE would change instruction addresses for the trap test, so `int3_x86_LDFLAGS` is important. Missing warning suppressions can break strict builds. Conditional openat2 entries must match configure detection.

## Test/Build Signals

Build success means all configured `check_PROGRAMS` compile for 32-bit x86 with required CPU flags. Test success depends on filtered stderr/stdout matching the listed expected files.
