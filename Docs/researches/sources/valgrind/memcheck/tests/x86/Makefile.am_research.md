# Research: sources/valgrind/memcheck/tests/x86/Makefile.am

## Purpose
This Automake fragment registers the x86 Memcheck instruction/regression tests, expected outputs, helper filters, and per-target compiler/linker flags.

## Important APIs and Data Structures
Important variables include `INSN_TESTS`, `EXTRA_DIST`, `check_PROGRAMS`, target-specific `*_SOURCES`, `*_CFLAGS`, `*_CXXFLAGS`, `*_LDADD`, and `*_LDFLAGS`. It uses configure conditionals such as `HAVE_CXX17`, `VGCONF_OS_IS_DARWIN`, and `VGCONF_OS_IS_FREEBSD`.

## Control Flow
At build-generation time it includes `Makefile.tool-tests.am`, declares distributed scripts and expected files, lists executable tests, conditionally enables the C++17 alignment test, and applies 32-bit/MMX/SSE compiler flags.

## Dependencies
It depends on top-level Valgrind configure substitutions for `@FLAG_M32@`, `$(FLAG_MMMX)`, `$(FLAG_MSSE)`, `@LDFLAG_NO_PIE@`, and OS conditionals.

## Integration Points
This file connects all local x86 source tests to `make check` and the Valgrind test runner. It also wires assembly companion sources such as `pushfpopf_s.S` and `tronical.S` to their executable targets.

## Risks
The list of expected files must stay aligned with `.vgtest` files and generated binaries. Architecture flags are essential; dropping them can compile the tests for the wrong ISA or fail inline assembly.

## Test/Build Signals
Successful build produces the x86 Memcheck test executables and distributes all expected output files. `make check` should run the listed tests with the intended stdout/stderr filters.
