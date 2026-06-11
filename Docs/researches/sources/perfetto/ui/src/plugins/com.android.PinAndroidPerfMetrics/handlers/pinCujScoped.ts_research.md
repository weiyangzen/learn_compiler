# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinCujScoped.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinCujScoped.ts`
Purpose: parses CUJ-scoped jank metrics, materializes a filtered janky-frame table, adds a debug slice track, and optionally focuses the first jank. Key symbols: `ENABLE_FOCUS_ON_FIRST_JANK`, `cujScopedTrackConfig()`, `focusOnFirstJank()`, and the weighted/app/sf filtering logic. Dependencies/integration: uses `expandProcessName`, `addDebugSliceTrack`, `focusOnSlice`, `Trace.engine.query`, and `NUM` decoding from query results. Risks/study notes: temp table names use random integers and are never cleaned up; first-jank focus query uses `LIMIT 1` without ordering; SQL uses direct interpolation; weighted metrics only add `jank_score > 0` filtering and change the displayed “name” column.
