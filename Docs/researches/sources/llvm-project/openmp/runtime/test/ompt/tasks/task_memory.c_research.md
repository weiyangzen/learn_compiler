# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/task_memory.c

## Purpose

Tests the OMPT `ompt_get_task_memory()` API from implicit task and task schedule callbacks. It verifies no task memory for implicit tasks and nonzero memory for explicit tasks, including a `firstprivate` task.

## Important APIs/Data Structures

- `USE_PRIVATE_TOOL` enables file-local callbacks.
- `ompt_get_task_memory()` is looked up and called in implicit task and task schedule callbacks.
- `on_ompt_callback_task_create()` assigns task IDs to explicit tasks.
- The program creates one plain task and one `firstprivate(x)` task.

## Control Flow

A two-thread parallel region creates two tasks under the master. The private OMPT tool reports implicit task begin/end memory state, task creation IDs, and task memory address/size/result during task scheduling. FileCheck expects null/zero for implicit tasks and nonzero memory with result 1 for scheduled explicit tasks.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, private tool support, and excludes older GCC versions.

## Integration Points

Directly validates the OMPT task-memory query API, not just callback occurrence. It also covers interaction with firstprivate task storage.

## Risks

Memory availability is callback-context-dependent; calling the API outside task schedule should return no memory. Runtime changes in task allocation size are tolerated by checking nonzero size rather than an exact value.

## Test/Build Signals

Passing output shows implicit task memory `(NULL, 0, 0)`, two task-create IDs, and two task-schedule records with nonnull memory addresses, positive sizes, and result 1.
