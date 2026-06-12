# Research: sources/newlib-cygwin/winsup/testsuite/Makefile.am

## Purpose
Automake definition for the Cygwin testsuite: builds the LTP helper library, enumerates check programs, wires the test runner, and prepares a minimal staged runtime.

## Important APIs/data structures
Defines `libltp.a`, `libltp_a_SOURCES`, `check_PROGRAMS`, `TESTS`, `XFAIL_TESTS`, `AM_CPPFLAGS`, `AM_LDFLAGS`, `LDADD`, `LOG_COMPILER`, exported `runtime_root`/`mingwtestdir`, and helper targets `check-local`, `check_programs`, and `clean-local`.

## Control flow
Automake builds `libltp.a`, links each test against the just-built Cygwin import library and support objects, stages `/tmp` plus busybox-based `sh`, `sleep`, and `ls`, then runs tests through `cygrun.sh`.

## Dependencies
Depends on GNU make/Automake, the built Cygwin tree, `libltp` sources and headers, busybox in `/usr/libexec/busybox/bin`, mingw subdir when enabled, and `cygrun.sh`.

## Integration points
Central integration point for API, LTP, pthread, posix_spawn, sample, and mingw loader tests, including the helper sources listed in this work item.

## Risks
The large manual test list can drift, expected failures can hide regressions, and runtime staging depends on local build-directory and busybox availability.

## Test/build signals
`make check` is the main runtime signal; `check_programs` builds tests without running, and `check-local` prepares the staged runtime.
