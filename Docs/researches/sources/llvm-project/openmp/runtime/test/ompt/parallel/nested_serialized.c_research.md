# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/nested_serialized.c

## Purpose

Tests nested parallel constructs when nested parallelism is disabled with `omp_set_nested(0)`. The outer region uses four threads, while each inner `num_threads(4)` region is serialized, and OMPT must still report nested parallel begin/end and implicit task events consistently.

## Important APIs/Data Structures

- `omp_set_nested(0)` forces inner parallel regions to serialize.
- `#pragma omp parallel num_threads(4)` appears at outer and inner levels.
- `print_ids()` walks active OMPT task ancestry.
- `print_fuzzy_address()` validates code-pointer attribution for region teardown.

## Control Flow

The outer team prints current and parent task IDs. Each thread encounters a nested `num_threads(4)` region that executes as a single-thread serialized region, prints three ancestor levels, and returns. The test then checks outer implicit barrier and parallel-end events, with a sorted `THREADS` pass that validates each worker's serialized nested region ancestry.

## Dependencies

Depends on OMPT support, `callback.h`, `<omp.h>`, lit/FileCheck, and excludes older GCC versions.

## Integration Points

Covers libomp's serialized nested parallel path, OMPT parallel begin/end callbacks, implicit task callbacks, implicit barriers, and task-frame ancestry through `print_ids()`.

## Risks

Serialized nested regions are easy to regress because they create logical parallel events without additional workers. The FileCheck comments explicitly tolerate some worker teardown ordering around barrier end and implicit task end.

## Test/Build Signals

Success means callback registration works, data pointers begin null, outer team size is four, inner requested team size is reported as four even though serialized, and parallel/implicit-task end events line up with fuzzy return-address checks.
