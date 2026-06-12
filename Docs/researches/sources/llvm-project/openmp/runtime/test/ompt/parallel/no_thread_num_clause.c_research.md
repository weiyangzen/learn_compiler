# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/no_thread_num_clause.c

## Purpose

Checks OMPT behavior for a parallel region without an explicit `num_threads` clause after setting the team size through `omp_set_num_threads(4)`. It ensures the requested team size, thread begin events, implicit tasks, and barrier teardown are reported correctly.

## Important APIs/Data Structures

- `omp_set_num_threads(4)` supplies the default team size.
- `#pragma omp parallel` uses that default instead of a clause.
- `print_ids()` and `print_fuzzy_address()` expose OMPT task ancestry and return address.

## Control Flow

The program sets the default thread count, enters a parallel region, prints task information from each thread, exits through the implicit parallel barrier, and prints the parallel return address. A first FileCheck pass validates callback names; the sorted pass validates master and three worker thread-begin and implicit-task timelines.

## Dependencies

Requires OMPT and `callback.h`; no direct `<omp.h>` include appears in the file because the helper header provides the needed OpenMP declarations in this test context.

## Integration Points

Tests that libomp reports default-team-size parallel regions equivalently to clause-specified regions through OMPT callbacks.

## Risks

A runtime could confuse requested team size with a missing clause or actual team size. Worker ordering at parallel end is nondeterministic, so checks avoid overconstraining the order of barrier end and implicit task end.

## Test/Build Signals

The expected signal is `requested_team_size=4`, one initial thread and three worker thread-begin callbacks, correct implicit task ancestry for all threads, and a fuzzy address match for the parallel return site.
