# Research: sources/perfetto/src/base/scoped_sched_boost.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/scoped_sched_boost.cc`
- Purpose: scoped process scheduling boost manager for Linux/Android, stacking requested policies/priorities and restoring baseline on scope exit.
- Important symbols: internal singleton `ThreadMgr`, `SchedOsHooks::{SetSchedConfig, GetCurrentSchedConfig}`, `ScopedSchedBoost::Boost`, move operations, test reset hook.
- Dependencies: `sched_*`, `setpriority/getpriority`, build flags, `StatusOr`, thread checker.
- Integration role: converts logical `SchedPolicyAndPrio` requests into OS scheduler/nice settings, choosing the maximum requested boost among nested scopes.
- Risks: despite names, code comments say management is for the whole process (`pid 0`), not per-thread; invalid boost entries can remain queued until later recalculation prunes them. Linux/Android only; other platforms return errors.
- Study notes: `kSchedOther` uses negative nice as higher boost, while `kSchedFifo` maps directly to RT priority.
