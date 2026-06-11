# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/BUILD.gn`
Purpose: GN manifest for graph algorithms.

Important symbols/configuration: exports `dominator_tree.sql`, `hierarchy.sql`, `partition.sql`, `scan.sql`, `search.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: packages general-purpose graph utilities for other modules.

Risks/study notes: none in build file beyond source ordering.
