# Research: sources/llvm-project/openmp/runtime/src/kmp_cancel.cpp

## Purpose

`kmp_cancel.cpp` implements OpenMP cancellation runtime entry points. It records cancellation requests for parallel/worksharing regions or taskgroups, checks cancellation points, provides a cancellation-aware barrier sequence, and exposes a query helper for current cancellation status. The code is active only when the `OMP_CANCELLATION` internal control variable enables cancellation.

## Important APIs/Data Structures

- `__kmpc_cancel(ident_t *loc_ref, kmp_int32 gtid, kmp_int32 cncl_kind)` requests cancellation for `parallel`, `loop`, `sections`, or `taskgroup`.
- `__kmpc_cancellationpoint(ident_t *loc_ref, kmp_int32 gtid, kmp_int32 cncl_kind)` checks whether the current cancellation point should cancel.
- `__kmpc_cancel_barrier(ident_t *loc, kmp_int32 gtid)` performs a regular barrier, checks team cancellation state, resets appropriate flags, and returns whether the caller should cancel.
- `__kmp_get_cancellation_status(int cancel_kind)` reports whether a matching cancellation is currently pending.
- `__kmp_omp_cancellation` gates all functional behavior.
- `kmp_team_t::t.t_cancel_request` stores cancellation requests for parallel, loop, and sections constructs.
- `kmp_taskgroup_t::cancel_request` stores taskgroup cancellation requests.
- `cancel_noreq`, `cancel_parallel`, `cancel_loop`, `cancel_sections`, and `cancel_taskgroup` are the relevant cancellation-kind states.

## Control Flow

`__kmpc_cancel` validates the request and, when cancellation is enabled:

1. For `parallel`, `loop`, and `sections`, it uses the current thread's team and attempts to change `t_cancel_request` from `cancel_noreq` to the requested kind with `compare_exchange_strong`.
2. If no request existed or the existing request matches, it optionally emits an OMPT `cancel_activated` callback and returns true.
3. For `taskgroup`, it finds the current task's taskgroup and performs the same compare/exchange on `taskgroup->cancel_request`.
4. If cancellation is disabled or the request conflicts, it returns false.

`__kmpc_cancellationpoint` checks the matching storage:

1. Team-scoped cancellation points return true only when the team's request matches the encountered cancellation kind.
2. Taskgroup cancellation points return the truth value of the current taskgroup cancellation request.
3. Matching detected cancellations optionally emit OMPT `cancel_detected` callbacks.

`__kmpc_cancel_barrier` first calls `__kmpc_barrier`, then checks the team cancel request. Parallel cancellation uses one extra barrier before clearing the flag. Loop and sections cancellation use two extra barriers so all threads observe the request and no thread races with flag reset.

## Dependencies

- Includes `kmp.h` for thread, team, task, taskgroup, cancellation enum values, atomics, and barrier declarations.
- Includes `kmp_i18n.h`, `kmp_io.h`, and `kmp_str.h`, though this file primarily uses runtime assertions and tracing macros from the included runtime headers.
- Includes `ompt-specific.h` when OMPT support is enabled.
- Calls `__kmp_threads`, `__kmp_get_gtid`, `__kmp_entry_thread`, `__kmpc_barrier`, and OMPT task-info/callback helpers.
- Uses `KMP_ATOMIC_LD_RLX` and direct assignment/atomic stores on team cancellation state.

## Integration Points

- Compiler-lowered `#pragma omp cancel` calls `__kmpc_cancel`.
- Compiler-lowered `#pragma omp cancellation point` calls `__kmpc_cancellationpoint`.
- Barrier-based cancellation patterns call `__kmpc_cancel_barrier` so cancellation can redirect threads after a synchronized point.
- Taskgroup cancellation integrates with the current task's `td_taskgroup`.
- Barrier implementation in `kmp_barrier.cpp` also observes and resets loop/sections cancellation state during normal barrier processing.
- OMPT tools receive activated and detected cancellation events through `ompt_callback_cancel` when optional OMPT callbacks are enabled.

## Risks

- Cancellation is ignored completely when `__kmp_omp_cancellation` is false; tests must set the ICV intentionally.
- Team cancellation uses a single request slot, so conflicting cancellation kinds assert in some detection paths rather than being merged.
- Taskgroup cancellation without a current taskgroup asserts in `__kmpc_cancel`, while cancellation points outside a taskgroup are ignored.
- `__kmpc_cancel_barrier` relies on extra barriers to avoid races when clearing `t_cancel_request`; changing that sequence can let threads miss or race with cancellation state.
- OMPT callback type selection must match the cancellation kind, or tools will see incorrect activated/detected flags.
- Direct reset of `t_cancel_request` must remain synchronized with all threads that might inspect it.

## Test/Build Signals

- Cancellation tests should cover disabled and enabled `OMP_CANCELLATION`.
- Parallel, loop, sections, and taskgroup cancellation should each verify request activation and cancellation-point detection.
- Barrier cancellation tests should confirm flag reset behavior and absence of runaway threads for loop/sections cancellation.
- Taskgroup tests should include cancellation inside and outside taskgroups to cover the asserted and ignored paths.
- OMPT-enabled tests should validate `ompt_cancel_activated` and `ompt_cancel_detected` callbacks for each cancellation kind.
- Build signals include successful compilation with and without `OMPT_SUPPORT`/`OMPT_OPTIONAL`.
