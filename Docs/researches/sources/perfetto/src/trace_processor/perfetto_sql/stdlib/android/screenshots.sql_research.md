# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/screenshots.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/screenshots.sql`
Purpose: surfaces screenshot slices used by Perfetto UI. Key symbol: `android_screenshots`. Integration role: filters `slice` + `args` down to screenshot instant events carrying `screenshot.jpg_image`. Risks/study: requires the expected category/name/arg key triple; typos or alternate encodings are excluded.
