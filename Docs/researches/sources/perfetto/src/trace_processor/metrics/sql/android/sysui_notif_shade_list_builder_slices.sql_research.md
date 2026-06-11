# Research: sources/perfetto/src/trace_processor/metrics/sql/android/sysui_notif_shade_list_builder_slices.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/sysui_notif_shade_list_builder_slices.sql`
- Purpose: extracts main-thread `ShadeListBuilder.buildList` slices and expands descendant relationships.
- Important symbols: `shade_list_builder_build_list_slices`; `slices_and_descendants` via `descendant_slice(parent.id)`.
- Dependencies/integration: imports `android.slices`; acts as the raw data source for the companion metric file.
- Risks/study notes: only main-thread slices with `dur > 0` are considered; descendant expansion can grow quickly on deep slice trees.
