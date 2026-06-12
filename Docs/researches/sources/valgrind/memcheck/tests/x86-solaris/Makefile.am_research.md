# Research: sources/valgrind/memcheck/tests/x86-solaris/Makefile.am

## Purpose
This Automake fragment defines the x86 Solaris Memcheck test programs, expected outputs, scripts, and architecture-specific compile flags.

## Important APIs and Data Structures
The key Automake variables are `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, and per-target `*_CFLAGS`. It also uses `SOLARIS_OLD_SYSCALLS` to conditionally add `scalar_obsolete`.

## Control Flow
At build-generation time it includes Valgrind's shared `Makefile.tool-tests.am`, registers expected `.vgtest`, `.stdout.exp`, and `.stderr.exp` files, then declares executables. Conditional blocks add obsolete-syscall coverage only for supported Solaris-like targets.

## Dependencies
It depends on top-level Valgrind Automake variables such as `@FLAG_M32@`, `@FLAG_W_NO_UNINITIALIZED@`, and conditional `SOLARIS_OLD_SYSCALLS`.

## Integration Points
This file wires the x86 Solaris C tests into `make check` and the Valgrind test runner. It also points `scalar_CFLAGS` at `../solaris`, which supplies the common Solaris scalar harness header.

## Risks
The fragment is tightly coupled to Valgrind configure substitutions and Solaris platform conditionals. Missing expected-output files or stale target lists will make tests silently excluded or fail during distribution checks.

## Test/Build Signals
Successful build signals are generated 32-bit x86 Solaris test binaries and inclusion of expected files in distribution archives. `make check` should discover all `check_PROGRAMS`, with `scalar_obsolete` present only under `SOLARIS_OLD_SYSCALLS`.
