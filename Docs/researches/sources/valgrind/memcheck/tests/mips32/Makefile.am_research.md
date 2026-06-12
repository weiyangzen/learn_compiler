# Research: sources/valgrind/memcheck/tests/mips32/Makefile.am

## Purpose
Defines the Automake build and distribution rules for MIPS32-specific Memcheck tests.

## Important APIs/data structures
Uses Automake variables `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, and target-specific `fadvise64_CFLAGS`.

## Control flow
The make fragment includes shared tool-test rules, distributes `filter_stderr`, expected outputs, and `.vgtest` files, builds `bad_sioc` and `fadvise64`, and adds `-Wno-uninitialized` for `fadvise64`.

## Dependencies
Depends on `$(top_srcdir)/Makefile.tool-tests.am` and the listed local test assets.

## Integration points
Integrates the MIPS32 test programs with Valgrind's regression test harness and expected-output filtering.

## Risks
Expected output assets must remain synchronized with source behavior. The uninitialized-value test requires suppressing compiler diagnostics to build cleanly.

## Test/build signals
`make check` for this directory should build both programs and run them through the `.vgtest` files using the distributed filter script.
