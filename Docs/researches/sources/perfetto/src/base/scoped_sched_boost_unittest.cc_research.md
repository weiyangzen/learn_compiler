# Research: sources/perfetto/src/base/scoped_sched_boost_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/scoped_sched_boost_unittest.cc`
- Purpose: mock-based and optional Linux integration tests for scoped scheduling boost.
- Important symbols: `MockSchedOsHooks`, `ScopedSchedBoostTest`, integration fixture saving/restoring initial config.
- Dependencies: gMock, status matchers, real scheduler APIs for root/non-root integration tests.
- Integration role: validates ordering rules, nesting semantics, move behavior, ignoring invalid configs, and real syscall error propagation.
- Risks/coverage gaps: Linux integration requires privilege or intentionally checks permission failures; no multithread/process interaction tests.
- Study notes: ordering test shows all `SCHED_OTHER` boosts sort below all `SCHED_FIFO` boosts, with larger numeric priority stronger within each policy.
