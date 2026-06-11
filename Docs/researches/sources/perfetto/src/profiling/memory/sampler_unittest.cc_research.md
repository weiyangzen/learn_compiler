# Research: sources/perfetto/src/profiling/memory/sampler_unittest.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/sampler_unittest.cc`
- Purpose: tests deterministic sampling behavior by seeding the global RNG.
- Important symbols/config: `TestLarge`, `TestSmall`, `TestSequence`.
- Dependencies/integration: exercises `Sampler` plus `GetGlobalRandomEngineLocked().seed(1)`.
- Risks/study notes: tests assume the standard library’s `default_random_engine` and exponential distribution behavior are stable enough for expected values in this environment.
