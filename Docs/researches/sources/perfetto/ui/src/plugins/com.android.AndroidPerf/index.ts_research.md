# Research: sources/perfetto/ui/src/plugins/com.android.AndroidPerf/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidPerf/index.ts`
- Purpose: command collection for Android performance debugging, mostly query-page shortcuts and debug track generation.
- Key symbols: commands for Binder graphs, monitor-contention graphs, sched latency, app process/intent starts, and `CounterByFtraceEventArgs`; helper `addAppProcessStartsDebugTrack()`.
- Dependencies: `QueryPagePlugin`, debug track helpers, `getTimeSpanOfSelectionOrVisibleWindow`, `Trace.omnibox`.
- Integration role: exposes reusable canned investigations over existing stdlib modules and raw ftrace/trace tables.
- Risks/study notes: heavy user-input interpolation into SQL; query results tabs are opened immediately without guarding for missing modules/tables beyond included modules; “Counter by ftrace event args” dynamically discovers keys from data.
