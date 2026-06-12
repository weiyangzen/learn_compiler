# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/taskgroup.c

## Purpose

Validates OMPT taskgroup synchronization callbacks around a task created inside a `#pragma omp taskgroup`.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(2)` and `#pragma omp master` create the task-producing context.
- `#pragma omp taskgroup` creates the synchronization region.
- `#pragma omp task` creates a child task that the group must wait for.
- `print_current_address()` ties callbacks to source locations.

## Control Flow

The master enters a taskgroup, prints the begin address, creates a child task, exits the group, and prints the end address. FileCheck expects taskgroup begin, wait begin/end, and taskgroup end events for the master task.

## Dependencies

Requires OMPT, `callback.h`, `<unistd.h>`, `<stdio.h>`, `%sort-threads`, and excludes older GCC versions.

## Integration Points

Exercises taskgroup-specific sync-region callbacks plus task create/schedule callback registration coverage through the common tool.

## Risks

Task scheduling can happen on either thread, but the taskgroup wait events must be associated with the master task. If the child task completes before the group wait, the callback sequence must still be emitted.

## Test/Build Signals

Passing output includes taskgroup begin/end and wait begin/end events with the same parallel/task IDs and code pointers matching adjacent current-address prints.
