# Research: sources/llvm-project/openmp/libompd/gdb-plugin/ompd/ompd_handles.py

## Purpose

This file defines small Python wrapper classes around opaque OMPD handle capsules. It gives the command layer object-oriented access to parallel regions, tasks, and threads while leaving actual handle allocation, lookup, and release to `ompdModule`.

## Important APIs/Data Structures

- `ompd_parallel` wraps a `parallel_handle` and caches per-thread `ompd_thread` objects, per-thread implicit `ompd_task` objects, and enclosing parallel information.
- `ompd_task` wraps a `task_handle` and caches associated parallel, generating task, scheduling task, task frames, and task frame flags.
- `ompd_thread` wraps a `thread_handle` and exposes current parallel, current task, thread id, and state queries.
- Methods mostly forward to `ompdModule.call_ompd_*` functions and convert returned capsules into wrapper objects.

## Control Flow

Wrapper construction only stores the incoming handle and initializes caches. A getter checks whether its cached value exists, calls the matching `ompdModule` function if needed, stores the returned handle or wrapper, and returns it. `ompd_thread.get_current_parallel_handle()` deliberately refreshes the handle on each call, while several task and parallel relationship getters cache after first lookup. Destructors are no-ops because the Python capsules returned by `ompdModule` carry C destructors that release OMPD handles.

## Dependencies

- `ompdModule` for all OMPD operations.
- OMPD capsule names and destructor behavior implemented in `ompdModule.c`.
- `ompd.py` and `ompd_address_space.py` consume these wrapper classes to implement commands and comparisons.

## Integration Points

`ompd_address_space.save_thread_object()` creates `ompd_thread` wrappers from thread-handle capsules. `ompd.py` uses `ompd_parallel` in `ompd parallel`, `ompd_task` in task-frame and stepping helpers, and `ompd_thread` in thread/current-context commands. The C extension returns either capsules, integers, tuples, `None`, or error codes, so these wrappers are the thin boundary where command code assumes successful capsule-returning calls.

## Risks

- False-like handle values are used as cache sentinels in several places; if a valid capsule-like value ever behaves false, lookup behavior would be wrong.
- Some methods do not guard against `None` or numeric error returns from `ompdModule`, so caller commands may construct wrappers around invalid values.
- Cached relationship handles can become stale after the inferior resumes or OpenMP runtime state changes.
- `get_current_parallel()` caches the `ompd_parallel` wrapper even though `get_current_parallel_handle()` refreshes its raw handle each call, creating a possible mismatch.
- The no-op destructors are correct only if all owning handles come from capsules with destructors; manually supplied handles would not be released here.

## Test/Build Signals

The wrappers are exercised by `ompd threads`, `ompd parallel`, `ompd icvs`, `ompd bt`, `ompd step`, and the OMPT comparison code. There is no independent build step for this Python file; failures typically show up as Python exceptions or OMPD error-code printouts from `ompdModule`.
