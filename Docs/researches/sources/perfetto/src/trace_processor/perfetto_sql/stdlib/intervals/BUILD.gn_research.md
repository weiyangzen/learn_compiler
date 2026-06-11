# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/BUILD.gn`
Purpose: GN manifest for interval utilities.

Important symbols/configuration: exports `create_intervals.sql`, `fill_gaps.sql`, `intersect.sql`, `mipmap.sql`, `overlap.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: packages reusable interval algebra utilities.

Risks/study notes: none beyond manifest composition.
