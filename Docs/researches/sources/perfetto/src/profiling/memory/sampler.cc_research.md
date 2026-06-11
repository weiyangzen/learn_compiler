# Research: sources/perfetto/src/profiling/memory/sampler.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/sampler.cc`
- Purpose: defines the single global PRNG used by the sampling subsystem.
- Important symbols/config: `GetGlobalRandomEngineLocked`.
- Dependencies/integration: returns a function-local static `std::default_random_engine`; callers are expected to externally serialize access.
- Risks/study notes: deterministic seeding is controlled by callers/tests, not here; despite the name, no locking occurs in this file.
