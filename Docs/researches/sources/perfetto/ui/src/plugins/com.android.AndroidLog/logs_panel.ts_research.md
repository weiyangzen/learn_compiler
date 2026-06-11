# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_panel.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/logs_panel.ts`
- Purpose: main Android Logs tab UI, including filter controls, paged virtualized grid, hover timestamp syncing, and SQL-backed filtering.
- Key symbols: `LogFilteringCriteria`, `LogPanel`, `LogsFilters`, `updateLogView()`, `updateLogEntries()`, `composeGlobMatch()`, `serializeTags()`, `LOG_PRIORITIES`.
- Dependencies: Mithril widgets, `QuerySlot`/`SerialTaskQueue`, `Trace.timeline`, `Store<LogFilteringCriteria>`, trace SQL helpers `escapeQuery`, `escapeSearchQuery`, `escapeRegexQuery`.
- Integration role: builds a temp `filtered_logs` table from filter state, then pages visible-window rows out of it for fast scrolling and synchronized timeline hover.
- Risks/study notes: `updateLogView()` recreates `filtered_logs` each filter change and relies on `AsyncDisposable` cleanup; text search uses `glob`, not full regex, and tag “regex” mode actually emits `tag glob ...` using `escapeRegexQuery`; no debounce on text input means frequent requerying.
