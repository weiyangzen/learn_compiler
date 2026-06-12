# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/dependences.c

## Purpose

Validates OMPT dependence reporting for two explicit tasks with `depend(out: x)` and `depend(in: x)`. It checks both per-task dependence arrays and the task-dependence pair linking producer to consumer.

## Important APIs/Data Structures

- `#pragma omp task depend(out : x)` creates the producer task.
- `#pragma omp task depend(in : x)` creates the consumer task.
- `ompt_get_thread_data()` prints the address of `x` for FileCheck binding.
- `OMPT_WAIT` and `OMPT_SIGNAL` keep the producer alive until the consumer is created.

## Control Flow

Inside a two-thread parallel master region, the program prints the implicit task, creates the output-dependent task, prints a fuzzy address and task info, creates the input-dependent task, then releases the producer. FileCheck verifies the dependence records and the dependency pair callback.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `<math.h>`, `<unistd.h>`, `%sort-threads`, and excludes older GCC versions.

## Integration Points

Covers `ompt_callback_task_create`, `ompt_callback_dependences`, and `ompt_callback_task_dependence` in the common task callback harness.

## Risks

The test depends on the address of `x` being reported consistently and on synchronization preventing the producer from completing too early. Some compiler codegen may alter return-address offsets, so checks use fuzzy address matching.

## Test/Build Signals

Passing output includes dependence arrays for producer and consumer, a task dependence pair from first to second task, and stable implicit task frame data around both task creations.
