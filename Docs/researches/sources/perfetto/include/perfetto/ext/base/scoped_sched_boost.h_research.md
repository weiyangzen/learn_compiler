# Research: sources/perfetto/include/perfetto/ext/base/scoped_sched_boost.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/scoped_sched_boost.h`
Purpose: RAII scheduler-priority boost for the current thread. Important symbols: `SchedPolicyAndPrio`, `SchedOsHooks`, and `ScopedSchedBoost::Boost`; policies model CFS-like `kSchedOther` and RT `kSchedFifo`. Dependencies/integration: returns `StatusOr`, uses `ThreadChecker`, and exposes hook injection for tests. Risks/study: support is Linux/Android-oriented; destructor must restore previous scheduling state, and using wrong priority ranges would be an integration hazard.
