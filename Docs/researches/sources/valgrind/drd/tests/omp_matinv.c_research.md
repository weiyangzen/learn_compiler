# Research: sources/valgrind/drd/tests/omp_matinv.c

## Purpose
OpenMP regression workload for `matinv`, used to check DRD behavior with compiler-generated parallel runtime synchronization.

## Important APIs/Data Structures
functions/methods: `new_matrix`, `delete_matrix`, `init_matrix`, `print_matrix`, `copy_matrix`, `multiply_matrices`, `gj`, `invert_matrix`, `identity_error`, `epsilon`, `usage`, `main`; macros/constants: `_GNU_SOURCE`; state variables: `s_trigger_race`, `i`, `from_rows`, `from_cols`, `from_row_first`, `from_row_last`, `from_col_first`, `from_col_last`, `to_rows`, `to_cols`, `to_row_first`, `to_row_last`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `new_matrix`, `delete_matrix`, `init_matrix`, `print_matrix`, `copy_matrix`, `multiply_matrices`, `gj`, `invert_matrix`, `identity_error`, `epsilon`, `usage`, `main`.

## Dependencies
includes `<assert.h>`, `<math.h>`, `<omp.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`; uses OpenMP, process/fork behavior.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
OpenMP runtime implementations can change synchronization internals and expected reports.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
