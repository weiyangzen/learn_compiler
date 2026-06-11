# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_waitable_atomic.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_waitable_atomic.h`
- Purpose: minimal wait/notify wrapper around `std::atomic` backed by address-based runtime waiters.
- Important symbols: runtime hooks `r1::wait_on_address`/`notify_by_address*`, `adaptive_wait_on_address`, and `waitable_atomic<T>`.
- Dependencies/integration: uses `_utils.h` timed spinning and delegated predicates, then falls back to runtime parking on address.
- Implementation notes: exposed API is intentionally narrow: `load`, `exchange`, `wait`, `notify_one_relaxed`. Waiting uses spin-then-block and rechecks the predicate after wakeup.
- Risks: no `store` or `notify_all` wrapper is exposed here, so callers must coordinate external writes carefully. Waiting is keyed on `this`, not `my_atomic`, which is fine only because the wrapper object is the wait-address identity.
