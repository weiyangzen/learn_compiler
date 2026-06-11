# Research: sources/perfetto/ui/src/components/widgets/sql/table_definitions.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table_definitions.ts`
- Purpose: opinionated built-in raw definitions for commonly used Perfetto SQL tables.
- Important symbols/config: exports `THREAD_TABLE`, `PROCESS_TABLE`, `SLICE_TABLE`, `ANDROID_LOGS_TABLE`, `SCHED_TABLE`, and `THREAD_STATE_TABLE`; embeds `imports`, `displayName`, `startsHidden`, and type metadata via `PerfettoSqlTypes`.
- Dependencies/integration: these are data-only `SqlTableDefinition`s intended to be resolved later into UI columns; several columns encode joins inline, including nested derived `upid` columns through `thread`.
- Risks/study notes: hidden columns (`cmdline`, `depth`, `parent_id`) shape default UX; `_viz_slices_for_ui_table` depends on module import `viz.slices`; inline derived columns mean raw definitions already carry nontrivial relational knowledge.
