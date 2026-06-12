# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/serialized.c

## Purpose

Tests serialized/undeferred task behavior and task-frame reporting inside a master region. It focuses on a task that does not run as a normal deferred worker task and validates parent/child frame relationships.

## Important APIs/Data Structures

- `omp_set_nested(0)` and a two-thread parallel region set the context.
- A task construct in the master region creates the serialized task path under test.
- `print_frame()`, `print_frame_from_outlined_fn()`, `print_ids()`, and `print_fuzzy_address()` expose frame and task ancestry.
- Math/address comparisons in the source help classify creator and task frames.

## Control Flow

The master records creator-frame information, creates a task in serialized conditions, and prints task ancestry before and after task execution. FileCheck verifies task create, schedule, task type flags for serialized/undeferred execution, and task end behavior.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `<math.h>`, `%sort-threads`, and excludes older GCC versions.

## Integration Points

Covers OMPT explicit task callbacks for serialized task execution, which differs from normal deferred task scheduling.

## Risks

This is frame-sensitive and compiler-outline-sensitive. Serialized task flags must be stable enough for FileCheck expectations, and scheduling may occur on the encountering thread.

## Test/Build Signals

Passing output shows correct parent task frame values, serialized task create/schedule events, task-end, and consistent ancestry through the surrounding implicit task.
