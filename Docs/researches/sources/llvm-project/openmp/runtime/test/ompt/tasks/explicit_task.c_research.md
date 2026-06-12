# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/explicit_task.c

## Purpose

Tests OMPT callback and task-frame reporting for a normal explicit task created inside a master region of a two-thread parallel team.

## Important APIs/Data Structures

- `omp_set_nested(0)` fixes nested behavior outside the explicit task focus.
- `#pragma omp task shared(condition)` creates the explicit task.
- `OMPT_SIGNAL`/`OMPT_WAIT` coordinate the task with the creator.
- `print_frame*`, `print_ids()`, and `print_fuzzy_address()` validate task frames and scheduling.

## Control Flow

Both parallel threads print implicit task context. The master creates an explicit task, the task signals when running and prints its frame/ancestry, while the creator prints the task creation return address and waits. A barrier then aligns both threads before parallel teardown. FileCheck tracks task create, schedule, task-end, barrier, and implicit task events.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `%sort-threads`, and excludes older GCC versions.

## Integration Points

Broad task callback integration test covering explicit task creation, scheduling between implicit and explicit tasks, task-end callbacks, and frame ancestry across the scheduling boundary.

## Risks

The task may execute on a worker rather than the master, so checks separate master creation from worker schedule events. Frame addresses can vary with compiler outlining.

## Test/Build Signals

Passing output shows null initial task data, explicit task create with the expected parent frame, schedule to and from the explicit task, task-end, and correct barrier/implicit task teardown.
