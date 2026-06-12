# Research: sources/valgrind/memcheck/tests/arm64/Makefile.am

## Purpose
This Automake file defines shared arm64 Memcheck architecture tests, currently the `bug484935` signal/register regression.

## Important APIs/Data Structures
It declares `dist_noinst_SCRIPTS = filter_stderr`, `EXTRA_DIST = bug484935.vgtest`, `check_PROGRAMS = bug484935`, and appends 64-bit build flags.

## Control Flow
Automake includes common tool-test rules, registers the filter and `.vgtest`, builds `bug484935`, and applies `@FLAG_M64@` to C/C++/assembler compilation.

## Dependencies
It depends on `Makefile.tool-tests.am`, configure flag substitutions, and the local source/filter files.

## Integration Points
The top-level Memcheck Makefile enters this directory when arm64 architecture tests are enabled. It separates architecture-wide tests from OS-specific arm64-linux/freebsd directories.

## Risks
The directory is small, so missing future expected files or filters would be easy to overlook. The current test assumes arm64 signal/register behavior.

## Test/Build Signals
Successful build and `.vgtest` execution of `bug484935` are the primary signals.
