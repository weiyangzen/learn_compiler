# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/fullTraceJankMetricHandler.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/fullTraceJankMetricHandler.ts`
Purpose: parses full-trace jank metric names and adds a debug slice track for matching jank slices. Key symbols: `FullTraceJankMetricHandler.match()` regexes `perfetto_ft_*-(weighted_)?missed_(frames|sf_frames|app_frames)`, `addMetricTrack()` preloads `android.frames.jank_type` and `slices.with_context`, and `fullTraceJankConfig()` builds the SQL/title. Dependencies/integration: uses `expandProcessName`, `Trace.engine.query`, and `addDebugSliceTrack` inside the PinAndroidPerfMetrics plugin flow. Risks/study notes: `isWeighted` is parsed but not used in SQL; `processName` is interpolated directly into SQL; filtering depends on `args.key = 'Jank type'` and helper SQL functions being present.
