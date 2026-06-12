# Research: sources/valgrind/drd/tests/std_thread.cpp

## Purpose
Regression test for C++ standard-library concurrency behavior in `std_thread`, ensuring DRD observes synchronization implemented by libstdc++/libc++ wrappers.

## Important APIs/Data Structures
functions/methods: `ANNOTATE_HAPPENS_BEFORE`, `t`, `thread::_M_start_thread`; macros/constants: `_GLIBCXX_SYNCHRONIZATION_HAPPENS_BEFORE`, `_GLIBCXX_SYNCHRONIZATION_HAPPENS_AFTER`; state variables: `main`, `t`, `__e`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `ANNOTATE_HAPPENS_BEFORE`, `t`, `thread::_M_start_thread`.

## Dependencies
includes `"../../drd/drd.h"`, `<iostream>`, `<thread>`, `<system_error>`; uses C++ threads/library synchronization, DRD annotations/client requests, process/fork behavior.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
C++ standard-library implementation details affect what DRD observes; client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
