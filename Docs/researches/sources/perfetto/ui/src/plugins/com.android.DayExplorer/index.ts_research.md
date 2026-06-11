# Research: sources/perfetto/ui/src/plugins/com.android.DayExplorer/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.DayExplorer/index.ts`
- Purpose: Day Explorer plugin for energy blame visualization, dynamic counter hierarchies, device-usage slices, and area-selection flamegraphs.
- Key symbols: `DAY_EXPLORER_TRACK_KIND`, plugin store schema, `addDayExplorerCounters()`, `addDayExplorerRecursive()`, `createDayExplorerFlameGraphPanel()`, `computeDayExplorerFlameGraph()`, `addDayExplorerUsage()`.
- Dependencies: `AndroidLongBatterySupport`, `StandardGroupsPlugin`, google3 day-explorer module, `CounterTrack.createMaterialized`, flamegraph utilities, persisted store state.
- Integration role: command-driven construction of a hierarchical energy workspace plus a custom selection tab that aggregates energy over the selected time span.
- Risks/study notes: only available when `google3` feature is present; recursive hierarchy queries may create many tracks; flamegraph ignores selected tracks and uses all Day Explorer tracks if at least one is in the selection.
