# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_manager.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_manager.ts`
- Purpose: state holder and TraceConfig generation orchestrator for enabled probes and their dependencies.
- Important symbols: `probesById`, `_traceConfig`, `enabledProbes`, `indirectlyEnabledProbes`, `setProbeEnabled()`, `genTraceConfig()`, `serializeProbes()/deserializeProbes()`, `getProbesOrderedByDep()`.
- Dependencies/integration: uses `TraceConfigBuilder`, `supportsPlatform()`, serialization schemas, probe `genConfig()` hooks.
- Risks/study notes: dependency ordering is recursive and cycle-checked; serialization only records enabled probes and setting state, not explicit disabled state.
