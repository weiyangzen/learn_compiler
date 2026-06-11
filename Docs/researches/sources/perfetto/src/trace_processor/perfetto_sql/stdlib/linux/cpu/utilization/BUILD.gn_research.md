# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/BUILD.gn`
Purpose: GN manifest for CPU utilization/cycle submodule.

Important symbols/configuration: exports `general.sql`, `process.sql`, `slice.sql`, `system.sql`, `thread.sql`, `thread_cpu.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: groups all cycle/utilization derivations.

Risks/study notes: ordering matters because higher-level files include lower-level ones.
