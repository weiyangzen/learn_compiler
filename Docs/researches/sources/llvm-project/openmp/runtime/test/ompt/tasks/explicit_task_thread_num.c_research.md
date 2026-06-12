# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/explicit_task_thread_num.c

## Purpose

Checks `ompt_get_task_info()` thread-number values for an undeferred explicit task executed by worker thread 1. Both the explicit task and its implicit parent should report `thread_num=1`.

## Important APIs/Data Structures

- Local `print_task_info_at()` calls `ompt_get_task_info()` for ancestor levels.
- `#pragma omp task if(0)` forces immediate execution on the encountering worker.
- `format_task_type()` and `ompt_get_thread_data()` come from `callback.h`.

## Control Flow

In a two-thread parallel region, only worker thread 1 creates an undeferred task. Inside that task, the program prints task info for level 0 (explicit task) and level 1 (implicit parent). FileCheck binds the worker ID and verifies both levels report `thread_num=1`.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, and compiler support for the noinline helper attribute.

## Integration Points

Targets the OMPT task-info API for explicit tasks, complementing callback-only explicit task tests.

## Risks

Undeferred execution must preserve the encountering thread number rather than reset to zero. Any change in task type flags or ancestor traversal would affect the check.

## Test/Build Signals

Passing output shows initial/parallel setup, the worker implicit task with `thread_num=1`, and explicit plus implicit ancestor task info both reporting `thread_num=1`.
