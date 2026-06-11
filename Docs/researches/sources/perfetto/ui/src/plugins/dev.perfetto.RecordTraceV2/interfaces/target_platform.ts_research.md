# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/target_platform.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/target_platform.ts`
- Purpose: canonical platform registry for recording flows.
- Important symbols: `TARGET_PLATFORMS`, `TargetPlatformId`.
- Dependencies/integration: used across probes, providers, targets, and UI routing.
- Risks/study notes: platform ids are literal-type-derived from the exported constant array.
