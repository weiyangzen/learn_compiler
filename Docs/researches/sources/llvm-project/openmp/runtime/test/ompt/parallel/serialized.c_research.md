# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/serialized.c

## Purpose

Tests nested `num_threads(1)` serialized parallel regions plus an explicit task, verifying OMPT parallel, implicit task, task scheduling, and return-address reporting in a single-thread hierarchy.

## Important APIs/Data Structures

- Outer and inner `#pragma omp parallel num_threads(1)` create serialized regions.
- `#pragma omp task` creates an explicit task inside the inner serialized region.
- `print_ids()` and `print_fuzzy_address()` validate task ancestry and code pointers.

## Control Flow

The initial task enters a one-thread outer parallel region, prints ancestry, enters another one-thread parallel region, prints deeper ancestry, creates an explicit task that prints four task levels, and exits both regions while printing fuzzy addresses. FileCheck validates the serialized parallel begin/end sequence and explicit task schedule/complete events.

## Dependencies

Requires OMPT and `callback.h`; older GCC versions are unsupported.

## Integration Points

Combines serialized parallel callback behavior with explicit task callbacks and is a close baseline for `parallel_if0.c`.

## Risks

Single-thread regions can be optimized by compilers/runtimes, so the test depends on libomp still emitting OMPT events. Return-address matching is fuzzy but still sensitive to codegen placement.

## Test/Build Signals

Passes when both serialized regions report requested team size one, the explicit task is created and completed under the nested implicit task, and parallel end callbacks include the expected code pointer identities.
