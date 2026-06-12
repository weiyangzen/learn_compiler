# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/region_in_expl_task_task_frames.c

## Purpose

Verifies task-frame ancestry when a parallel region is encountered inside an explicit task that is executed immediately with `if(0)`. It ensures frames for the nested implicit task, explicit task, outer implicit task, and initial task are distinguishable.

## Important APIs/Data Structures

- Outer `#pragma omp parallel num_threads(2)` creates the first team.
- `#pragma omp task if(0)` creates an undeferred explicit task.
- Inner `#pragma omp parallel num_threads(2)` creates a parallel region inside that explicit task.
- `print_ids(level)` emits OMPT frame and task type data.

## Control Flow

Only outer thread 0 creates the undeferred explicit task. That task immediately enters a two-thread inner parallel region, and inner thread 0 prints task information for four ancestor levels. FileCheck binds frame values from task creation and parallel begin callbacks and checks them against the printed ancestry.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `%sort-threads`, and FileCheck.

## Integration Points

Covers interaction between task scheduling callbacks and nested parallel callbacks, especially the `ompt_frame_t` values passed across explicit-task boundaries.

## Risks

Frame fields are highly sensitive to compiler outlining and runtime bookkeeping. A mismatch can indicate either a real OMPT regression or a codegen/frame-address convention change.

## Test/Build Signals

Success requires initial task begin, outer and inner parallel begin events, explicit task create/schedule events, and printed task levels with expected task types and frame values.
