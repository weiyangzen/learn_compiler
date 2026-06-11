# Research: sources/perfetto/ui/src/plugins/org.chromium.ETM/index.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ETM/index.ts`
- Purpose: small plugin that surfaces an ETM session counter as a timeline track.
- Important symbols: `ChromiumEtmPlugin`, static `id = 'org.chromium.ETM'`, SQL query selecting `ts, value` from `counter` joined to `counter_track` where `name = "ETMSession"`.
- Dependencies/integration: uses `CounterTrack.createMaterialized`, registers a summary group `ETM`, and adds one child track `ETM Session ID`.
- Risks/study notes: no guard for absent counters; track creation depends on underlying query returning something useful but otherwise stays harmless.
