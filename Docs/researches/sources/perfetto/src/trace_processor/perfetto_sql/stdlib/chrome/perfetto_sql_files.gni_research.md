# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/perfetto_sql_files.gni

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/perfetto_sql_files.gni`
Purpose: centralized manifest of Chrome stdlib SQL files for GN consumers. Important configuration: `chrome_stdlib_sql_files` enumerates top-level files and subdirectory files such as `scroll_jank/*` and `scroll_jank_v4.sql`. Dependencies: referenced by `chrome/BUILD.gn` and potentially Chromium-side build logic per comments. Integration role: source-of-truth file list for packaging/rolling. Risks/study notes: omission or ordering changes here affect the built stdlib without touching SQL logic.
