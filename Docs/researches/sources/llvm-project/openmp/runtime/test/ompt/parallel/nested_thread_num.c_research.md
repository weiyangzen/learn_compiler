# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/nested_thread_num.c

## Purpose

Extends the nested parallel callback test with explicit checks for `team_size` and `thread_num` fields in implicit task callbacks and task-info output. It uses two-thread outer and inner teams to make thread-number expectations easier to verify.

## Important APIs/Data Structures

- `omp_set_nested(1)` and two `num_threads(2)` regions create nested teams.
- `print_frame()`, `print_frame_from_outlined_fn()`, `print_ids()`, and `print_fuzzy_address()` expose frame and task-info state.
- `OMPT_SIGNAL`/`OMPT_WAIT` wait for all four nested workers before teardown.

## Control Flow

The initial thread records a frame, then a two-thread outer region prints frame and task ancestry. After a barrier, each outer thread creates a two-thread nested region, prints nested frame and task info, waits until four nested participants have arrived, and records explicit and implicit barrier callbacks. The FileCheck `THREADS` block tracks thread numbers for master and worker implicit tasks through nested levels.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, `<unistd.h>`, and a compiler/runtime combination not excluded by the UNSUPPORTED line.

## Integration Points

Connects implicit task callback arguments (`team_size`, `thread_num`) with `ompt_get_task_info()` ancestry and barrier events. It is a regression test for libomp nested-team metadata.

## Risks

Thread-number checks are fragile if runtime scheduling or team reuse changes callback ordering. The test uses barriers and condition waits, but parent matching for some worker nested tasks remains intentionally broad.

## Test/Build Signals

Passing output shows requested team size two at both levels, master implicit tasks with `thread_num=0`, worker tasks with stable nonzero thread numbers, correct barrier begin/end events, and matching fuzzy return addresses.
