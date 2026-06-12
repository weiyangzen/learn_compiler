# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/task_in_joinbarrier.c

## Purpose

Validates an explicit task that executes while an implicit task is in the parallel-region join barrier. It checks that task frames and ancestry are still valid when scheduling occurs from the barrier context.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(2)` creates the team.
- `#pragma omp master` creates a `#pragma omp task shared(condition)`.
- `OMPT_SIGNAL`/`OMPT_WAIT` coordinate the task with the master.
- Frame and task helpers from `callback.h` inspect ancestry before and during the join barrier.

## Control Flow

The master creates a task and waits until it starts. Both implicit tasks proceed toward parallel-region end; a worker can execute the explicit task while in the implicit join barrier. FileCheck expects task schedule events inside the barrier and verifies task levels where the implicit task's frame fields are null in the join context.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `%sort-threads`, and FileCheck.

## Integration Points

Exercises OMPT scheduling while the runtime is tearing down a parallel region, a path important for tools that sample task ancestry during barriers.

## Risks

Scheduling location is timing-sensitive. The test uses synchronization but still relies on runtime behavior that executes the task from a worker at join-barrier time.

## Test/Build Signals

Passing output shows explicit task create, implicit parallel barrier callbacks, task schedule from implicit to explicit task during the barrier, correct task frame ancestry, and task end before implicit task end.
