# Research: sources/valgrind/memcheck/tests/mips64/Makefile.am

## Purpose
Defines Automake build and distribution rules for MIPS64-specific Memcheck tests.

## Important APIs/data structures
Uses `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, and `fadvise64_CFLAGS`.

## Control flow
Includes shared tool-test rules, distributes filter and expected-output files, builds `bad_sioc` and `fadvise64`, and compiles `fadvise64` with uninitialized warnings disabled.

## Dependencies
Depends on `$(top_srcdir)/Makefile.tool-tests.am` and local `.vgtest`/expected-output assets.

## Integration points
Hooks MIPS64-specific syscall tests into the Valgrind regression harness.

## Risks
Expected stderr differs from MIPS32 in filtering details, so the local script must stay aligned with outputs.

## Test/build signals
`make check` should build and execute both MIPS64 test programs through the Valgrind test harness.
