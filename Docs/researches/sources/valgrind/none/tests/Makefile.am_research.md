# Research: sources/valgrind/none/tests/Makefile.am

## Purpose
Defines the top-level Nulgrind test suite: common tests, architecture/OS/platform subdirectories, distributed expected-output files, filters, and build rules for many regression test programs.

## Important APIs/Data Structures
Important Automake structures include conditional `SUBDIRS`, `DIST_SUBDIRS`, `dist_noinst_SCRIPTS`, `noinst_HEADERS`, `EXTRA_DIST`, and `check_PROGRAMS`. Per-test variables define flags, sources, dependencies, and link libraries.

## Control Flow
The file includes `Makefile.tool-tests.am`, appends subdirectories based on configured architectures, OSes, and platforms, lists scripts and expected outputs for distribution, declares check programs, and conditionally enables tests based on configure probes such as static libc, nested functions, ifunc, close-range, timers, and OS support.

## Dependencies
Depends on Valgrind configure conditionals, pthreads, resolver libraries, realtime libraries, VEX static libraries, sanitizer flags, platform warning flags, and generated shared objects for TLS tests.

## Integration Points
It integrates all generic Nulgrind tests with arch-specific subdirectories such as `amd64`, platform-specific directories such as `amd64-linux`, and the Valgrind regression harness through `.vgtest`, `.stdout.exp`, `.stderr.exp`, filters, and prerequisite scripts.

## Risks
The file is large and highly conditional; missing an expected-output variant can break distribution or platform tests. OS-specific link flags are easy to skew. Generated shared library dependencies must match runtime rpath behavior.

## Test/Build Signals
`make check` should build the configured `check_PROGRAMS` and run `.vgtest` cases through Nulgrind. Failures surface as compile/link errors, missing distributed expected files, or stderr/stdout diffs.
