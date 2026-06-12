# Research: sources/valgrind/drd/tests/matinv.c

## Purpose
DRD regression source `matinv.c` focuses on the concurrency pattern implied by its name and supplies a concrete workload for the Valgrind test harness.

## Important APIs/Data Structures
types/classes: `gj_threadinfo`; functions/methods: `new_matrix`, `delete_matrix`, `init_matrix`, `print_matrix`, `copy_matrix`, `multiply_matrices`, `gj`, `invert_matrix`, `identity_error`, `epsilon`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `tid`, `rows`, `cols`, `r0`, `r1`, `s_nthread`, `i`, `from_rows`, `from_cols`, `from_row_first`, `from_row_last`, `from_col_first`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `new_matrix`, `delete_matrix`, `init_matrix`, `print_matrix`, `copy_matrix`, `multiply_matrices`, `gj`, `invert_matrix`, `identity_error`, `epsilon`, `main`.

## Dependencies
includes `<assert.h>`, `<math.h>`, `<limits.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`; uses pthread, pthread barriers, process/fork behavior.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
risk is mainly regression drift: changing the synchronization pattern can invalidate expected `.stderr.exp` or `.stdout.exp` files.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
