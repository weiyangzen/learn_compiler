# Research: sources/perfetto/ui/src/plugins/com.android.WearLongBatteryTracing/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.WearLongBatteryTracing/index.ts`
Purpose: conditionally adds Wear OS CUJ, mode, and raw battery-gauge tracks for qualifying statsd-triggered traces. Key symbols: `VALID_SUBSCRIPTION_IDS`, `findAtoms()`, `addCounterTrack()`, `addSliceTrack()`, `addModes()`, `addRawBatteryGauge()`, and `addCujs()`. Dependencies/integration: depends on `StandardGroupsPlugin`, several internal `INCLUDE PERFETTO MODULE google3...` modules, and atom presence on the `Statsd Atoms` track. Risks/study notes: behavior is highly gated by hardcoded subscription IDs and internal module/table names; URIs derive directly from human-readable names.
