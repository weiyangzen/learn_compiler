# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.FlowEventsPanel/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.FlowEventsPanel/index.ts`
- Purpose: registers the Flow Events area-selection subtab.
- Important symbols/config: selection tab id `flow_events`, name `Flow Events`, priority `-100`; only renders content when `trace.flows.selectedFlows.length > 0`.
- Dependencies/integration/risks: directly uses core-only `TraceImpl` flow state, which the comment notes is not yet pluginized.
