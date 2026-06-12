# Research: sources/valgrind/drd/tests/local_static.cpp

## Purpose
Regression test for C++ standard-library concurrency behavior in `local_static`, ensuring DRD observes synchronization implemented by libstdc++/libc++ wrappers.

## Important APIs/Data Structures
types/classes: `Singleton`; functions/methods: `Singleton`, `thread_func`, `main`; state variables: `value`, `main`, `thread`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `Singleton`, `thread_func`, `main`.

## Dependencies
includes `<cstdio>`, `<vector>`, `<pthread.h>`; uses pthread.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `local_static_SOURCES        = local_static.cpp`.

## Risks
C++ standard-library implementation details affect what DRD observes.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `local_static_SOURCES        = local_static.cpp`.
