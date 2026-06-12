# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/task_late_fulfill.c

## Purpose

Validates OMPT task schedule status `ompt_task_late_fulfill` for a detached task whose event is fulfilled after the detached task has returned and a dependent task exists.

## Important APIs/Data Structures

- `omp_event_handle_t` and `omp_fulfill_event()` implement detached task fulfillment.
- `#pragma omp task detach(event) depend(out : f_event) shared(f_event) if(0)` creates the detached producer.
- `#pragma omp task depend(in : f_event)` creates a dependent task.
- `#pragma omp taskwait` waits for completion.

## Control Flow

A three-thread parallel region is set by the RUN environment. The master creates an undeferred detached task that stores its event handle, creates a dependent task, calls `omp_fulfill_event`, and waits. FileCheck expects a detach schedule status followed by a late-fulfill schedule status to the sentinel task ID.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `OMP_NUM_THREADS=3`, and modern detach-clause compiler support. GCC/older Clang/ICC exclusions are documented in the source.

## Integration Points

Covers OMPT detach completion semantics and dependence interaction for detached tasks.

## Risks

The file notes temporary expectations around codegen for detached `if(0)` tasks. Compiler support and libomp's gomp-interface behavior are major compatibility risks.

## Test/Build Signals

Passing output shows requested team size three, task creation with dependences, schedule into the detached task, `ompt_task_detach`, and then `ompt_task_late_fulfill`.
