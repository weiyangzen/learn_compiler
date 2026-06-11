# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_rtm_rw_mutex.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_rtm_rw_mutex.h`
- Purpose: reader-writer analogue of `rtm_mutex`, supporting speculative reader/writer transactions plus upgrade/downgrade.
- Important symbols: `rtm_rw_mutex`, nested `scoped_lock`, `rtm_type`, `write_flag`, exported hooks `acquire_writer`, `acquire_reader`, `upgrade`, `downgrade`, `try_acquire_*`, `release`, and `set_name`.
- Dependencies/integration: privately inherits `spin_rw_mutex`; uses profiling and runtime `r1` implementations for all substantive locking operations.
- ABI/implementation notes: `write_flag` is separately aligned to `speculation_granularity` 64, suggesting contention coordination for speculation-aware writes.
- Risks: upgrade/downgrade semantics depend entirely on runtime implementation. The lock is explicitly unfair and spinning, so starvation/fallback behavior needs investigation outside this header.
