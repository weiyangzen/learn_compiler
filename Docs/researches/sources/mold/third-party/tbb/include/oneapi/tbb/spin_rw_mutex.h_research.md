# Research: sources/mold/third-party/tbb/include/oneapi/tbb/spin_rw_mutex.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/spin_rw_mutex.h`
Implements an unfair spinning RW mutex with writer preference. Important symbols mirror `rw_mutex`: lock bits, `lock/try_lock`, `lock_shared/try_lock_shared`, `upgrade`, `downgrade`, and `speculative_spin_rw_mutex` alias via TSX support. Depends on mutex helpers, `atomic_backoff`, profiling, and `_rtm_rw_mutex.h`. Integration role: fast RW primitive when critical sections are short and busy-waiting is acceptable. Risks/study notes: writer preference can starve readers under contention; upgrade path is lock-free but delicate.
