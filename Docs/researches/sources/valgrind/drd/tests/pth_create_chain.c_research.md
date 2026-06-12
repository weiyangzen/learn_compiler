# Research: sources/valgrind/drd/tests/pth_create_chain.c

## Purpose
Regression test for POSIX pthread behavior around `create chain`, checking that DRD models the synchronization primitive and its misuse accurately.

## Important APIs/Data Structures
functions/methods: `thread_func`, `main`; state variables: `s_thread`, `s_arg`, `thread_count`, `attr`, `main`, `i`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `thread_func`, `main`.

## Dependencies
includes `<assert.h>`, `<limits.h>`, `<stdlib.h>`, `<stdio.h>`, `<pthread.h>`, `"config.h"`; uses pthread.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `pth_create_chain_CFLAGS     = $(AM_CFLAGS)`; `pth_create_chain_CFLAGS     += -D__EXTENSIONS__`.

## Risks
C++ standard-library implementation details affect what DRD observes.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison; per-target build metadata includes: `pth_create_chain_CFLAGS     = $(AM_CFLAGS)`; `pth_create_chain_CFLAGS     += -D__EXTENSIONS__`.
