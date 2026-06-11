# Research: sources/systemtap/runtime/dyninst/stat_runtime.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/stat_runtime.h`
Shared-memory-backed dyninst `Stat` allocation/access helpers, with per-context and aggregate storage via offptrs. It integrates statistical aggregations into the same relocation-safe memory model as maps/globals. Risks are dependence on `_stp_runtime_num_contexts`, single-allocation layout assumptions, and minimal locking (`STAT_LOCK/UNLOCK` no-ops here).
