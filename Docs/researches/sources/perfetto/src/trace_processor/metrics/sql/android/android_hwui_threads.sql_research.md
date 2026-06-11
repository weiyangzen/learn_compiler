# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_hwui_threads.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_hwui_threads.sql`
Purpose: templated helper defining main/render/GPU-completion/HWC-release thread sets and their relevant slices for an allowlisted process set.

Important symbols/configuration: template variables `{{table_name_prefix}}` and `{{process_allowlist_table}}`; derived views/tables for thread IDs and slices, plus parsed `vsync`/`idx` values from slice names.

Dependencies/integration: reusable helper for other HWUI/jank analyses; depends on `thread`, `process`, `slice`, and `thread_track`.

Risks: heavy reliance on exact thread names and slice naming formats; templated names must stay consistent across callers.

Study notes: this is infrastructure SQL, not a standalone metric output.
