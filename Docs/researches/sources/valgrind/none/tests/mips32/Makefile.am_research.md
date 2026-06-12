# Research: sources/valgrind/none/tests/mips32/Makefile.am

## Purpose
This Automake fragment defines the MIPS32-specific `none` tool tests for Valgrind. It declares generated test programs, distributed expected-output files, Valgrind test descriptors, helper scripts, and architecture-specific build flags.

## Important APIs/Data Structures
- `dist_noinst_SCRIPTS` distributes `filter_stderr` without installing it.
- `EXTRA_DIST` enumerates `.vgtest`, `.stdout.exp`, and `.stderr.exp` fixtures for the MIPS32 test suite.
- `check_PROGRAMS` declares C and C++ test executables built for `make check`.
- `AM_CFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS` append `@FLAG_M32@`.
- Per-target variables add special flags: `allexec_CFLAGS` suppresses nonnull warnings, MSA tests use `@FLAG_MSA@`, and `bug320057_mips32_LDFLAGS` links `-lrt`.

## Control Flow
Automake consumes this file during build-system generation. During test builds, it compiles each `check_PROGRAMS` target with the configured 32-bit MIPS flags and makes the fixture files available to the test runner. Conditional `!VGCONF_HAVE_PLATFORM_SEC` sections apply MSA flags only where those tests are enabled.

## Dependencies
The file depends on the top-level `Makefile.tool-tests.am`, Autoconf substitutions such as `@FLAG_M32@`, `@FLAG_MSA@`, and `@FLAG_W_NO_NONNULL@`, and the presence of the listed source, `.vgtest`, and expected-output files.

## Integration Points
This is the central manifest connecting local MIPS32 C/C++ tests with Valgrind's test harness. The listed files in this work item are either compiled through `check_PROGRAMS`, distributed through `EXTRA_DIST`, or provided as a stderr filter script.

## Risks
The list contains duplicate entries for several tests, which may be intentional legacy churn but increases maintenance risk. Missing expected-output files or source files fail distribution or check builds. ISA-specific fixtures must remain aligned with compiler flags and runtime architecture.

## Test/Build Signals
Useful signals are Automake generation without missing-file errors, successful `make check` target compilation, and Valgrind harness runs finding the expected `.vgtest` and `.exp` files. Link failures around `bug320057-mips32` point at `-lrt` or POSIX shared-memory availability.
