# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_scoped_lock.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_scoped_lock.h`
- Purpose: generic RAII lock wrappers for mutexes exposing standard `lock`/`try_lock` or shared-lock APIs.
- Important symbols: `unique_scoped_lock<Mutex>` and `rw_scoped_lock<Mutex>`.
- Dependencies/integration: relies on `__TBB_ASSERT`; otherwise only assumes mutex member functions like `lock`, `unlock`, `lock_shared`, `upgrade`, `downgrade`.
- Implementation notes: these wrappers assume mutex operations do not throw. `rw_scoped_lock` tracks writer/reader mode via `m_is_writer`.
- Risks/study notes: unlike standard library lock wrappers, there is no adopt/defer state. Upgrade path sets `m_is_writer = true` before calling `upgrade()`, so correctness assumes `upgrade()` preserves consistent state even if it internally releases/reacquires.
