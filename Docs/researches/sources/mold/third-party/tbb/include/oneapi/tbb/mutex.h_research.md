# Research: sources/mold/third-party/tbb/include/oneapi/tbb/mutex.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/mutex.h`

Purpose: simple non-recursive, non-fair mutex implementation using a waitable atomic flag.

Important symbols/configuration:
- Public type `tbb::mutex` with `scoped_lock = unique_scoped_lock<mutex>`.
- Traits: `is_rw_mutex = false`, `is_recursive_mutex = false`, `is_fair_mutex = false`.
- Locking primitives: `lock()`, `try_lock()`, `unlock()`.

Dependencies/integration:
- Uses `detail/_waitable_atomic.h` for `waitable_atomic<bool>`.
- Uses `profiling.h` and `_mutex_common.h` for ITT instrumentation (`create_itt_sync`, `call_itt_notify`).

Risks:
- Implementation is minimal spin-then-wait on a single boolean; fairness is explicitly false.
- `unlock()` uses `exchange(false)` then `notify_one_relaxed()`, relying on comments about barrier requirements and the atomic implementation for correctness.
- No shared/read mode.

Study notes:
- Good example of new-style oneTBB synchronization primitives delegating parking to `waitable_atomic` instead of a heavier OS mutex.
- `try_lock()` uses a fast relaxed load before `exchange(true)` to avoid unnecessary writes.
