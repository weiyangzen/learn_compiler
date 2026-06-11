# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLog/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/index.ts`
- Purpose: top-level Android logcat plugin registering tracks, a persistent logs tab, area-selection aggregation, and search support.
- Key symbols: `DEFAULT_STATE`, `AndroidLogPluginState`, `getMachineIds()`, `THREADS_QUERY`, `ProcessGroup`, plugin `onTraceLoad()`.
- Dependencies: `createAggregationTab`, `LogPanel`, `AndroidLogSelectionAggregator`, `createAndroidLogTrack` / per-process / per-thread renderers, `TrackNode`, `escapeSearchQuery`, `ANDROID_LOGS_TRACK_KIND`.
- Integration role: discovers `android_logs`, builds a hierarchy `Android logs -> process -> thread`, persists filter state in mounted store, and exposes “Show android logs tab”.
- Risks/study notes: machine IDs are inferred from `machine`, not necessarily only machines with logs; process/thread grouping is based on current `android_logs` contents; track descriptions include an external docs link.
