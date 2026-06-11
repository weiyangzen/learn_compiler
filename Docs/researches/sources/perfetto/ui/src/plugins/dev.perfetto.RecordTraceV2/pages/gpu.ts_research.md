# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/gpu.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/gpu.ts`
- Purpose: GPU-focused probes for frequency, memory, work period, render stages, and Mali-specific counters/fence events.
- Important symbols/config: `gpuFreq()`, `gpuMemory()`, `gpuWorkPeriod()`, `gpuRenderStages()`, `gpuMaliCounters()`, `gpuMaliFenceEvents()`.
- Dependencies/integration: generates ftrace and dedicated GPU data source configs through `TraceConfigBuilder`.
- Risks/study notes: Mali counters use a very large hardcoded counter ID list and a fixed polling period; render-stages/mali descriptions embed operational instructions but enforcement is external.
