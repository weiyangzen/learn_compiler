# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_rtm_mutex.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_rtm_mutex.h`
- Purpose: declaration-side wrapper for a speculative RTM-backed spin mutex.
- Important symbols: `rtm_mutex`, nested `scoped_lock`, internal state enum `rtm_state`, exported runtime hooks `r1::acquire`, `r1::try_acquire`, `r1::release`, and `set_name`.
- Dependencies/integration: privately inherits `spin_mutex`, uses profiling hooks, and delegates actual lock mechanics to runtime `r1` functions.
- ABI/implementation notes: `alignas(max_nfs_size)` makes the mutex cache-line-sized/aligned. `scoped_lock` records both owning mutex pointer and transaction-vs-real-lock state.
- Risks: behavior is mostly opaque from this header because critical logic is in exported runtime functions. RTM/speculation paths are architecture-sensitive; fallback/abort behavior must be studied in the implementation source, not inferred here.
