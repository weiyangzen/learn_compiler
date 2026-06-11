# Research: sources/mold/third-party/tbb/src/tbb/market.h

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/market.h`
- Purpose: declaration of the permit-manager-backed `market`.
- Important symbols: `market` class, `update_allotment`, demand counters, client vectors, `num_priority_levels`.
- Dependencies: public `rw_mutex`, allocators, `task_arena.h`, `permit_manager.h`, `pm_client.h`.
- Integration role: runtime interface between arenas and worker-permit allocation.
- Risks: internal state mixes signed counters for demand and limits; correctness assumes all mutations go through the guarded API.
