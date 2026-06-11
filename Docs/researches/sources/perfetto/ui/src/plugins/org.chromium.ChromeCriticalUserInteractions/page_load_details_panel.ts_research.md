# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/page_load_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/page_load_details_panel.ts`
- Purpose: specialized details panel for `chrome_page_loads`.
- Important symbols: `PageLoadDetailsPanel`, `Details` schema with named fields such as `Navigation start`, `FCP`, `LCP`, `DOMContentLoaded`, `performance.mark timings`, `Navigation ID`, `Browser process`, `URL`.
- Dependencies/integration: relies on the reusable SQL-backed `Details` widget and Perfetto time/process/url field helpers.
- Risks/study notes: strong example of declarative details schemas. Null-sensitive fields use `skipIfNull`/`skipIfEmpty` rather than custom render logic.
