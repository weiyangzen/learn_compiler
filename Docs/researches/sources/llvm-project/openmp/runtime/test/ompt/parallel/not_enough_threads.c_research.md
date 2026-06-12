# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/not_enough_threads.c

## Purpose

Verifies OMPT callback reporting when the program requests four threads but `OMP_THREAD_LIMIT=2` restricts actual parallelism. The runtime should preserve the requested team size while only producing callbacks for the actual limited team.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(4)` requests a four-thread team.
- The lit RUN line sets `OMP_THREAD_LIMIT=2`.
- `print_ids()` and `print_fuzzy_address()` expose task ancestry and the parallel return address.

## Control Flow

The region executes with the environment-imposed limit, prints task ancestry from the available threads, and exits through the implicit parallel barrier. FileCheck verifies the requested size and only the expected master/worker callback patterns under the thread limit.

## Dependencies

Requires OMPT, `callback.h`, FileCheck, `%sort-threads`, and an environment honoring `OMP_THREAD_LIMIT=2`.

## Integration Points

Covers the interaction between OpenMP environment limits and OMPT parallel/implicit task reporting. It is important for tools that distinguish requested and actual team sizes.

## Risks

If libomp changes how it reports requested versus actual team size, this test will fail. Output order is still subject to worker scheduling, especially around implicit barrier teardown.

## Test/Build Signals

Success shows `requested_team_size=4`, a limited actual callback set, correct implicit barrier behavior, and no initial data pointer contamination.
