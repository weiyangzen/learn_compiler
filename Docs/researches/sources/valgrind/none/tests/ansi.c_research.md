# Research: sources/valgrind/none/tests/ansi.c

## Purpose
This compile-focused test ensures public Valgrind headers can be included by source compiled with `-ansi`. It targets regressions such as C++-style comments or non-ANSI constructs in headers.

## Important APIs/Data Structures
The file includes `valgrind.h` plus tool headers for Memcheck, Helgrind, Callgrind, and DRD. `main()` performs no runtime work and returns zero.

## Control Flow
Compilation is the meaningful test. Runtime control flow is a single `main()` returning success.

## Dependencies
The test depends on `config.h`, standard `<stdio.h>` and `<assert.h>`, and relative includes for Valgrind tool headers. The build sets the C dialect to ANSI.

## Integration Points
The top-level none-tests `Makefile.am` distributes `ansi.stderr.exp` and `ansi.vgtest`, conditionally adds `ansi` to `check_PROGRAMS`, and sets `ansi_CFLAGS = $(AM_CFLAGS) -ansi`.

## Risks
The test does not exercise header macros at runtime; it only catches parser/dialect incompatibilities surfaced by inclusion. Compiler-specific interpretation of `-ansi` can affect whether the test is enabled.

## Test/Build Signals
The primary success signal is a clean compile under `-ansi`; runtime success is just exit code zero.
