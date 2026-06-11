# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/utils.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/utils.ts`
- Purpose: shared UI/SQL helpers for the scroll-jank plugin.
- Important symbols: URI constants, `renderSliceRef()`, `renderSqlRef()`, `trackEventRefTreeNode()`, `stdlibRef()`, `infoTooltip()`, `rows()`, `fromSqlBool()`.
- Dependencies/integration: bridges trace selection, SQL refs, extension-driven table tabs, SQL module metadata, and small conversion helpers.
- Risks/study notes: URI constants here use `perfetto.ChromeScrollJank#...`, while the main plugin registers `org.chromium.ChromeScrollJank#...`; that mismatch can break `renderSliceRef` navigation from panels using these constants. `rows()` is intentionally for small result sets only.
