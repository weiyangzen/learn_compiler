# Research: sources/perfetto/ui/src/core/metatracing.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/metatracing.ts`
- Purpose: UI-side metatrace recorder and exporter for Perfetto-format metatrace packets.
- Important symbols/config: feature flags `alwaysOnMetatracing` and `detailedMetatracing`; `enableMetatracing`, `disableMetatracingAndGetTrace`, `traceEvent`, `traceEventBegin/End`, `flattenArgs`. `MetatraceTrackId` reserves track ids for JS main thread and omnibox status.
- Dependencies/integration: depends on generated `protos` and `protobufjs/minimal`; `load_trace.ts` enables engine metatracing based on this module’s global state.
- Risks/study notes: global mutable state (`enabledCategories`, `traceEvents`) means session-wide behavior. Buffer is capped by shifting old entries, which is O(n). `flattenArgs` emits `''` as the key for scalar root values.
