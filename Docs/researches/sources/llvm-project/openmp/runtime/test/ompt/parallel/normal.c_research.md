# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/normal.c

## Purpose

Baseline OMPT test for a normal four-thread parallel region. It validates the standard callback sequence for thread creation, parallel begin/end, implicit task begin/end, and the implicit parallel barrier.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(4)` creates the team under test.
- `print_ids()` checks task and parallel IDs at current and parent levels.
- `print_fuzzy_address()` verifies the code pointer for the parallel region end.

## Control Flow

`main` enters a four-thread parallel region and every thread prints current and parent task IDs. On exit, libomp emits implicit barrier and task-end callbacks. The simple FileCheck pass checks event presence, while the `THREADS` prefix validates callback arguments for the initial and worker threads.

## Dependencies

Requires OMPT and `callback.h`; lit drives `%libomp-compile-and-run`, `%sort-threads`, and FileCheck.

## Integration Points

This is the baseline integration point for the common OMPT callback test harness and many more specialized parallel tests reuse the same expected event vocabulary.

## Risks

The test is sensitive to callback naming, `parallel_id` clearing at barrier end, and worker teardown ordering. It intentionally checks worker events with DAG-style ordering where the runtime permits variation.

## Test/Build Signals

Passing means no callback registration failures, null initial data pointers, `requested_team_size=4`, valid task hierarchy for all four implicit tasks, and matching implicit barrier/end events.
