# Research: sources/valgrind/none/tests/x86-darwin/Makefile.am

## Purpose
Defines the Automake harness for 32-bit x86 Darwin none-tests in this subdirectory.

## Important APIs/Data Structures
`dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS` are the important build variables.

## Control Flow
Automake includes the top-level tool-test rules, distributes the filter and expected `.vgtest` artifacts, builds `bug341419`, `bug350062`, and `cet_nops_gs`, and applies 32-bit MMX/SSE flags.

## Dependencies
Depends on `Makefile.tool-tests.am`, configured `@FLAG_M32@`, `FLAG_MMMX`, and `FLAG_MSSE`.

## Integration Points
Integrates Darwin-specific x86 tests into the common Valgrind test runner.

## Risks
Missing feature flags or unsupported 32-bit Darwin toolchains will prevent these tests from building.

## Test/Build Signals
Build signal is that the listed check programs are compiled and the scripts/expected files are included in distribution.
