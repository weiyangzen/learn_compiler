# Research: sources/valgrind/memcheck/tests/Makefile.am

## Purpose
Top-level Automake test manifest for Memcheck tests. It selects architecture-, OS-, and platform-specific subdirectories, distributes expected-output assets, and defines the broad set of generic Memcheck test programs and per-target compiler/linker flags.

## Important APIs/Data Structures
Important Automake variables include `SUBDIRS`, `DIST_SUBDIRS`, `dist_noinst_SCRIPTS`, `noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, per-target `_SOURCES`, `_CFLAGS`, `_CXXFLAGS`, `_LDFLAGS`, `_LDADD`, and conditionals such as `VGCONF_ARCHS_INCLUDE_AMD64`, `VGCONF_OS_IS_SOLARIS`, `HAVE_REALLOCARRAY`, `HAVE_ALIGNED_CXX_ALLOC`, and compression/debug-feature guards.

## Control Flow
Automake processes platform conditionals to choose subdirectories, then builds `check_PROGRAMS` and packages `.vgtest`, `.stderr.exp`, `.stdout.exp`, scripts, suppressions, and variant expected files from `EXTRA_DIST`. Later sections add optional programs under feature guards and tune flags to preserve intended runtime warnings or assembly/debug behavior.

## Dependencies
Includes `$(top_srcdir)/Makefile.tool-tests.am`. Depends on configure-time feature variables and compiler warning flag substitutions. Several targets link platform libraries such as `-lpthread`, `-lm`, `-lsocket`, `-lnsl`, or `-lmalloc` when needed.

## Integration Points
This file is the hub that connects generic Memcheck tests to the Valgrind test harness. It delegates platform-specific coverage to subdirectories such as `amd64`, `amd64-linux`, `amd64-solaris`, `amd64-freebsd`, `arm64`, `arm64-linux`, and `arm64-freebsd`.

## Risks
Small manifest edits can silently drop tests, package the wrong expected output, or build tests with flags that optimize away the bug being tested. Warning-suppression flags are often intentional because tests deliberately use undefined values or invalid allocation sizes.

## Test/Build Signals
Primary signals are `make check` membership, generated distribution contents, and successful compilation under the guarded platform/compiler matrix. Expected outputs listed beside `.vgtest` files are the oracle for harness comparison.
