# Research: sources/perfetto/src/profiling/memory/scoped_spinlock.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/scoped_spinlock.cc`
- Purpose: implements slow-path acquisition and poisoning support for a tiny cross-ABI spinlock.
- Important symbols/config: retry/sleep constants, `PoisonSpinlock`, `ScopedSpinlock::LockSlow`.
- Dependencies/integration: uses `usleep` backoff and atomics; intended for shared-memory coordination where a mutex would be too heavy or ABI-sensitive.
- Risks/study notes: `Try` mode eventually gives up after roughly 1s worth of retry/sleep cycles; `blocked_us_` is approximate and based only on sleep count, not raw spin time.
