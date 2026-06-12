# Research: sources/valgrind/auxprogs/Makefile.am

## Purpose

`auxprogs/Makefile.am` defines build, distribution, install, clean, and auxiliary-test rules for Valgrind's auxiliary programs. It builds listener/debug-info tools, platform-specific `getoff` helpers, and make targets for external GSL and Linux Test Project checks under Valgrind.

## Important APIs and Data Structures

- `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `LTP_FILTERS`, and `LTP_PATCHES` declare distributed scripts, filters, patches, docs, and support files.
- `bin_PROGRAMS` builds `valgrind-listener` and `valgrind-di-server` with platform-specific flags.
- `noinst_PROGRAMS` builds primary and optional secondary `getoff-<arch>-<os>` programs.
- `auxchecks`, `auxclean`, `ltpchecks`, and `ltpclean` are user-facing make targets.
- GSL variables define version, URL, checksum, tarball/source/build locations, default `GSL_CFLAGS`, and selected test directories.
- LTP variables define version, URL, checksum, source location, patching, configure/build flow, and test invocation.

## Control Flow

Automake expands program rules and platform conditionals. `gsl-check` downloads and verifies GSL, unpacks and patches it, autoreconfs it, configures/builds/runs its check suite, then runs selected GSL tests under `vg-in-place` and compares filtered output. `ltp-check` downloads and verifies LTP, applies patches, configures and builds syscall tests, then calls `ltp-tester.sh` with `VALGRIND` and parallelism environment.

Clean/install hooks delegate to noinst program/dSYM handling and auxiliary clean targets. Platform conditionals add static Android flags, Solaris libraries, and Darwin linker workarounds.

## Dependencies

This file depends on top-level `Makefile.all.am`, Automake conditionals and substitution variables, C sources such as `valgrind-listener.c`, `valgrind-di-server.c`, and `getoff.c`, external tools (`wget`, checksum command, `tar`, `patch`, `autoreconf`, `make`), GSL 1.6, and LTP 20260130.

## Integration Points

It connects auxiliary binaries to the main Valgrind build and exposes extended validation workflows beyond the core testsuite. `vg-in-place`, suppressions, expected GSL output, LTP filters, and LTP patches all integrate with these targets.

## Risks

External downloads make checks network- and mirror-dependent. Checksums must match exact tarballs. Platform-specific Automake variable names are generated from configure substitutions and can break if naming changes. GSL and LTP expected output is sensitive to architecture, compiler flags, libc/kernel behavior, and Valgrind diagnostics. Clean rules remove unpacked sources but keep tarballs.

## Test and Build Signals

Signals include `make` successfully building the auxiliary programs, `make auxchecks` producing only expected GSL output or matching the x86 expected file, `make ltpchecks` completing through `ltp-tester.sh`, and `make clean`/install hooks handling generated auxiliary artifacts.
