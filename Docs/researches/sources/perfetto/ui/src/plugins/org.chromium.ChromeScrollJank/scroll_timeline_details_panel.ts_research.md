# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_details_panel.ts`
- Purpose: details panel for the v3-style scroll timeline model.
- Important symbols: `scrollUpdateData` structure, `queryScrollUpdateData()`, `renderSliceDetails()`, `renderScrollDetails()`, `renderReferences()`, and related-track/stdlib reference helpers.
- Dependencies/integration: ties the model table to `chrome_scroll_update_info`, related plugin tracks, shared reference utilities, and table-definition aware SQL refs.
- Risks/study notes: file clearly separates plugin-model fields from stdlib fields, which helps reasoning. Parent-vs-top-level behavior is driven entirely by `parentId`.
