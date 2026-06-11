# Research: sources/mold/third-party/tbb/src/tbb/concurrent_monitor_mutex.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/concurrent_monitor_mutex.h`
- Purpose: lightweight internal mutex for monitor waitsets, implemented as spin-then-block with either futexes or a lazily constructed semaphore.
- Important symbols: `concurrent_monitor_mutex`, `lock()`, `unlock()`, `destroy()`, `my_flag`, `my_waiters`, `get_semaphore()`.
- Dependencies: `_utils.h` for `timed_spin_wait_until`, `_aligned_space.h`, `semaphore.h`, `<mutex>` for one-time semaphore init.
- Integration role: serializes waitset mutations in `concurrent_monitor_base` without depending on heavier public mutex types.
- Configuration: `__TBB_USE_FUTEX` switches between futex-backed waiting and semaphore-backed waiting; non-futex mode uses static `my_init_mutex`.
- Risks: correctness depends on `destroy()` only running after all users stop; waiter count is approximate and only used as a wakeup hint; `unlock()` relies on `exchange(0)` as the releasing operation before testing waiters.
