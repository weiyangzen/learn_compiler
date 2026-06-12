# Research: sources/valgrind/drd/tests/annotate_static.cpp

## Purpose
Exercises DRD/Helgrind annotation handling for `static` scenarios, verifying that client requests create or suppress synchronization/race reports as intended.

## Important APIs/Data Structures
functions/methods: `AnnotateIgnoreReadsBegin`, `AnnotateIgnoreReadsEnd`, `thread_func`, `main`; state variables: `s_i`, `s_j`, `i`, `main`, `tid`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `AnnotateIgnoreReadsBegin`, `AnnotateIgnoreReadsEnd`, `thread_func`, `main`.

## Dependencies
includes `<pthread.h>`, `<stdio.h>`, `"../../drd/drd.h"`; uses pthread, DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `annotate_static_SOURCES     = annotate_static.cpp`; `annotate_static_CXXFLAGS    = $(AM_CXXFLAGS) @FLAG_W_NO_UNUSED_FUNCTION@`.

## Risks
client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `annotate_static_SOURCES     = annotate_static.cpp`; `annotate_static_CXXFLAGS    = $(AM_CXXFLAGS) @FLAG_W_NO_UNUSED_FUNCTION@`.
