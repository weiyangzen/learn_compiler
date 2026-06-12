# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/task_early_fulfill.c

## Purpose

Validates OMPT task schedule status `ompt_task_early_fulfill` for a detached task whose event is fulfilled before normal completion/dependency consumption.

## Important APIs/Data Structures

- `#pragma omp task detach(event) ... if(0)` creates an undeferred detached task.
- `omp_fulfill_event()` fulfills the detach event.
- Task create and task schedule callbacks report detach and fulfill status values.

## Control Flow

Inside a parallel master region, the program creates a detached task, arranges for its event to be fulfilled early, and waits for task completion. FileCheck expects task creation, a schedule into the task, a schedule to a sentinel second task with `ompt_task_early_fulfill`, and final completion scheduling.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, detach-clause compiler support, and excludes older GCC/Clang and ICC where detach is unsupported or incompatible.

## Integration Points

Covers OpenMP detach-event semantics in the OMPT task scheduler callback path.

## Risks

Detach support is compiler-version sensitive. The exact status order can change if codegen for detached `if(0)` tasks changes, which the source comments call out in the related late-fulfill test.

## Test/Build Signals

Passing output includes requested team setup, detached task create, task schedule with `ompt_task_switch`, then `ompt_task_early_fulfill`, then `ompt_task_complete`.
