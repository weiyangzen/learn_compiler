# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/reduction/empty_reduce.c

## Purpose

Validates OMPT reduction callbacks for a single-thread reduction loop, including the `NOWAIT` build variant. It ensures even an effectively empty/simple reduction emits begin and end events.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(1)` creates the reduction context.
- `#pragma omp for reduction(+ : sum) FOR_CLAUSE` performs the reduction with optional `nowait`.
- The callback tool reports `ompt_event_reduction_begin` and `ompt_event_reduction_end`.

## Control Flow

The test compiles once normally and once with `-DNOWAIT`, runs the same loop, and FileCheck matches the parallel/implicit task IDs followed by one reduction begin/end pair for that task.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, FileCheck, and non-GCC compiler support per UNSUPPORTED.

## Integration Points

Covers the OMPT reduction callback path for the simplest single-thread reduction and confirms the `nowait` variant still reports the reduction scope.

## Risks

Runtime optimizations could elide reduction instrumentation for one thread or for nowait. The test uses a large loop to preserve the reduction construct.

## Test/Build Signals

Passes when both normal and `NOWAIT` runs emit reduction begin/end for the same parallel/task IDs.
