# Research: sources/valgrind/memcheck/tests/ppc32/Makefile.am

## Purpose

`ppc32/Makefile.am` wires the 32-bit PowerPC Memcheck instruction tests into the automake test build. It declares scripts, expected-output files, test programs, and compiler flags for ISA 2.05 and ISA 2.07 coverage.

## Important APIs and Data Structures

Important automake variables are `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `power_ISA2_05_CFLAGS`, `BUILD_FLAGS_ISA_2_07`, `ISA_2_07_FLAG`, and `power_ISA2_07_CFLAGS`.

## Control Flow

Automake includes `Makefile.tool-tests.am`, distributes the local stderr filter and expected files, builds `power_ISA2_05` and `power_ISA2_07`, and conditionally adds ISA 2.07 flags and `-DHAS_ISA_2_07` when `HAS_ISA_2_07` is true.

## Dependencies

It depends on top-level Valgrind automake infrastructure, `@FLAG_M32@`, `$(AM_CFLAGS)`, `$(WERROR)`, assembler/compiler support for PowerPC options, and the adjacent `.c`, `.vgtest`, and `.exp` files.

## Integration Points

The file integrates ppc32-specific tests with `make check` and Valgrind's generated test harness. The `-I$(top_srcdir)/include` flag exposes Valgrind headers used by adjacent sources.

## Risks

Incorrect ISA gating can cause builds to fail on older assemblers or skip intended Power8 coverage. Expected-output files must stay aligned with endian, assembler, and FP phased-out instruction support.

## Test and Build Signals

Signals are successful `make check` program builds with `@FLAG_M32@`, correct conditional compilation of `power_ISA2_07`, and matching stdout/stderr expectations through the ppc32 harness.
