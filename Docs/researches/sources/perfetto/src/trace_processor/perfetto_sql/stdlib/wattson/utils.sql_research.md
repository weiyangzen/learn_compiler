# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/utils.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/utils.sql`
Purpose: small shared helpers for window selection and interval-intersection compatibility, plus reusable bitmask macros. Important symbols: `_wattson_markers_window` extracts a single `wattson_start`/`wattson_stop` pair; `_ii_subquery` wraps tables with `_auto_id AS id`; `_dsu_dep` returns sentinel policy `255`; `_bitmask8`, `_extract_bit`, and `_policy_mask` encode policy/CPU membership logic. Dependencies/integration: used across nearly every Wattson SQL module. Risks/study notes: marker handling assumes exactly one marker pair by convention; the DSU sentinel is duplicated conceptually in other files and must remain consistent.
