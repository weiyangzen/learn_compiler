# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/startup_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/startup_details_panel.ts`
- Purpose: manual details panel for `chrome_startups`.
- Important symbols: local `Data` interface, `load()` query against `chrome_startups`, `Time.fromRaw`, `asUpid`, `DurationWidget`, `Timestamp`, `SqlRef`.
- Dependencies/integration: uses direct SQL, type parsers (`LONG`, `NUM`, `STR`, `STR_NULL`), and common details/tree widgets.
- Risks/study notes: query aliases `durTofirstVisibleContent` and TS field `durToFirstVisibleContent` differ only by casing; code handles this explicitly. Missing `launchCause` is optional and omitted from UI.
