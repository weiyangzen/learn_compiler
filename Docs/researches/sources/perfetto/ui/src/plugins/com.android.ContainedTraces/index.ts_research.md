# Research: sources/perfetto/ui/src/plugins/com.android.ContainedTraces/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.ContainedTraces/index.ts`
- Purpose: renders externally supplied “contained traces” metadata as slice tracks under an “Other traces” group.
- Key symbols: `ContainedTrace` interface, `onTraceLoad(ctx, args)`.
- Dependencies: `AndroidLongBatterySupport`, `SourceDataset`, plugin args rather than trace contents.
- Integration role: converts plugin activation arguments into synthetic timeline slices with a `link` column to a trace UUID URL.
- Risks/study notes: track SQL is built by concatenating many `UNION ALL` literals; no escaping of subscription/trigger strings is visible; timestamps and durations are expected in milliseconds and converted to ns.
