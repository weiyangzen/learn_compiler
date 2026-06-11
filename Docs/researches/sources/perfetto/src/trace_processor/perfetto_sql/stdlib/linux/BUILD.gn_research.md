# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/BUILD.gn`
Purpose: GN manifest for Linux stdlib bundle.

Important symbols/configuration: sources are `block_io.sql`, `devfreq.sql`, `irqs.sql`, `threads.sql`; deps are `cpu`, `memory`, `perf`.

Dependencies: imported `perfetto_sql.gni`, plus module deps.

Integration role: top-level Linux package entrypoint.

Risks/study notes: build dependency graph makes CPU/memory/perf modules transitively available to Linux consumers.
