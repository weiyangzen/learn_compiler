# Research: sources/valgrind/drd/tests/Makefile.am

## Purpose
Describes how the DRD regression suite is packaged and built, including expected outputs, helper scripts, conditional test programs, and platform-specific compiler/linker settings.

## Important APIs/Data Structures
Automake variables: `dist_noinst_SCRIPTS`, `noinst_SCRIPTS`, `noinst_HEADERS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, `LDADD`, and per-target flags.

## Control Flow
Automake evaluates top-level script/header/test lists, then conditional `if HAVE_*` and `if VGCONF_*` blocks append targets and adjust flags for platform and feature availability.

## Dependencies
uses POSIX semaphores, C++ threads/library synchronization, OpenMP, DRD annotations/client requests, dynamic loading, signals or contexts, C11 threads.

## Integration Points
Integrated into Valgrind's Automake test build through `Makefile.tool-tests.am`; `.vgtest` files and expected outputs use the programs and filters declared here.

## Risks
dynamic loader behavior and library paths can differ by OS; named semaphore cleanup can leave stale host resources after interrupted runs; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
This is the Automake source for DRD tests: it declares distributed scripts, headers, expected outputs, conditional `check_PROGRAMS`, and per-target compiler/linker flags.
