# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_model.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/scroll_timeline_model.ts`
- Purpose: builds the main scroll-timeline model table by combining `chrome_scroll_update_info` with step templates.
- Important symbols: `StepTemplate`, `ScrollUpdateClassification`, `SCROLL_TIMELINE_TABLE_DEFINITION`, `createScrollTimelineModel()`, `queryStepTemplates()`, `checkColumnNameIsValidOrReturnNull()`.
- Dependencies/integration: uses stdlib `chrome.chrome_scrolls`, `generateSqlWithInternalLayout`, `escapeQuery`, and local `rows()` helper.
- Risks/study notes: strong defensive design around template column-name validation because stdlib and plugin can evolve independently. Parent slices and stage slices are interleaved at even/odd depths, with plugin-assigned monotonically increasing IDs.
