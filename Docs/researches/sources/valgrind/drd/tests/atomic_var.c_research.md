# Research: sources/valgrind/drd/tests/atomic_var.c

## Purpose
DRD regression source `atomic_var.c` focuses on the concurrency pattern implied by its name and supplies a concrete workload for the Valgrind test harness.

## Important APIs/Data Structures
functions/methods: `sync_add_and_fetch`, `thread_func_1`, `thread_func_2`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `sync_add_and_fetch`, `s_x`, `g_dummy`, `s_y`, `main`, `i`, `n_threads`, `tid`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `sync_add_and_fetch`, `thread_func_1`, `thread_func_2`, `main`.

## Dependencies
includes `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `"../../config.h"`; uses pthread.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
