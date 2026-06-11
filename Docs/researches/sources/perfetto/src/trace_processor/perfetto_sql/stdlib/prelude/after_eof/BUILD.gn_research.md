# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/BUILD.gn`
- Registers the post-EOF prelude modules (`casts.sql`, `core.sql`, `counters.sql`, `cpu_scheduling.sql`, `events.sql`, `gpu.sql`, `memory.sql`, `slices.sql`, `tracks.sql`, `views.sql`). Integration: central bundle of common typed wrappers/macros loaded after built-in EOF handling. Risk: missing a file here silently drops public surface.
