# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/nested.c

## Purpose

Exercises fully enabled nested OpenMP parallel regions under OMPT. The outer and inner teams both request four threads, synchronize with explicit and implicit barriers, and print task/frame data so the FileCheck trace can validate parent/child parallel IDs, implicit task ancestry, barrier events, and return-address attribution.

## Important APIs/Data Structures

- `omp_set_nested(1)` and `#pragma omp parallel num_threads(4)` enable and create nested teams.
- `#pragma omp barrier` separates task-begin traffic from nested-region activity.
- `print_frame()`, `print_frame_from_outlined_fn()`, `print_ids()`, and `print_fuzzy_address()` come from `callback.h` and expose OMPT task frames, task IDs, parallel IDs, and approximate code pointers.
- `OMPT_SIGNAL` and `OMPT_WAIT` serialize nested workers enough for deterministic callback checking.

## Control Flow

`main` enables nested parallelism, records the initial frame, enters a four-thread outer team, prints each outer implicit task, waits at an explicit barrier, and then every outer thread creates a four-thread nested team. Nested workers print task ancestry, signal a shared condition, wait for all sixteen nested participants, pass another barrier, and then report the barrier/parallel-end return address. FileCheck has a lightweight first run for callback names and a sorted `THREADS` run for detailed master and worker timelines.

## Dependencies

Requires libomp with OMPT support, `callback.h`, `<omp.h>`, `<unistd.h>`, and compiler support for the outlined-frame helper path. The test is unsupported on older GCC versions listed in the file.

## Integration Points

Covers the OMPT callbacks used by the common callback test tool: parallel begin/end, implicit task begin/end, explicit barrier, implicit parallel barrier, mutex callbacks used by helpers, task-frame lookup, and code-pointer matching. It integrates with lit via `%libomp-compile-and-run`, `%sort-threads`, and FileCheck prefixes.

## Risks

The trace is sensitive to scheduling, worker ordering, frame-address availability, and exact callback code-pointer behavior. The test mitigates ordering with barriers and `OMPT_WAIT`, but task ancestry for nested worker threads is intentionally matched loosely where the parent region cannot be identified reliably.

## Test/Build Signals

Passes when all requested callbacks register, initial data pointers are null, each team reports the expected IDs and frames, nested workers emit implicit barrier and implicit task end events, and fuzzy code-address checks match the expected return addresses. Build failure or FileCheck mismatches signal OMPT callback, frame, or nested-parallel regressions.
