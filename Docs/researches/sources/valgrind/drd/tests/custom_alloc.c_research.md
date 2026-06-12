# Research: sources/valgrind/drd/tests/custom_alloc.c

## Purpose
DRD regression source `custom_alloc.c` focuses on the concurrency pattern implied by its name and supplies a concrete workload for the Valgrind test harness.

## Important APIs/Data Structures
functions/methods: `get_superblock`, `custom_alloc`, `custom_free`, `make_leak`, `main`; macros/constants: `SUPERBLOCK_SIZE`, `RZ`; state variables: `size2`, `main`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `get_superblock`, `custom_alloc`, `custom_free`, `make_leak`, `main`.

## Dependencies
includes `<unistd.h>`, `"tests/sys_mman.h"`, `<assert.h>`, `<stdlib.h>`, `"../drd.h"`; uses DRD annotations/client requests.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
