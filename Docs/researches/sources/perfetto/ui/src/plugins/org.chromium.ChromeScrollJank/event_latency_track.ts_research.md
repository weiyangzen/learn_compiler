# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_track.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_track.ts`
- Purpose: track renderer over the EventLatency model table.
- Important symbols: `createEventLatencyTrack(trace)`, `rootTableName`, dataset schema (`id`, `ts`, `dur`, `name`, `depth`), color override for `JANKY_LATENCY_NAME`.
- Dependencies/integration: ties `EVENT_LATENCY_TRACK.tableName` to `SliceTrack`, `SourceDataset`, `EventLatencySliceDetailsPanel`, and shared slice colorizer.
- Risks/study notes: straightforward adapter layer; model correctness is far more important than renderer logic here.
