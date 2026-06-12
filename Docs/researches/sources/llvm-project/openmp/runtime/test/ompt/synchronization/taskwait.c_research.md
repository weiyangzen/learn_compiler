# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/taskwait.c

## Purpose

Validates OMPT taskwait synchronization callbacks for a master thread waiting on an explicit child task.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(2)` and `#pragma omp master` define the task context.
- `#pragma omp task` creates work to wait for.
- `#pragma omp taskwait` emits taskwait begin/wait/end callbacks.
- `print_current_address()` verifies the taskwait return address.

## Control Flow

The master creates one child task, executes `taskwait`, and prints a current address after the wait. FileCheck expects taskwait begin, wait begin, wait end, taskwait end, and then the address probe.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `%sort-threads`, FileCheck, and excludes older GCC versions.

## Integration Points

Covers the taskwait sync-region path used by tools to observe explicit task synchronization.

## Risks

If the child task completes early, the runtime must still report a taskwait region. The check is strict about adjacent taskwait end and current address output.

## Test/Build Signals

Passing output shows all taskwait and wait callbacks registered and emitted with consistent task/parallel IDs and a matching code pointer.
