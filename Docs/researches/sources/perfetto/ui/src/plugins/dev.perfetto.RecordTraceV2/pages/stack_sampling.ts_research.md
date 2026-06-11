# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/stack_sampling.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/stack_sampling.ts`
Purpose: defines the stack-sampling page backed by `linux.perf`. Important symbols: `stackSamplingRecordSection()`, `tracedPerf()`, slider `samplingFreq`, textarea `procs`, and the generated `perfEventConfig` with `timebase` and `callstackSampling.scope`. Dependencies/integration: uses protobuf `PerfEvents.PerfClock.PERF_CLOCK_MONOTONIC` and `TraceConfigBuilder.addDataSource('linux.perf')`. Risks/study notes: filtering is only by target cmdline strings; there is no PID parsing here, and wildcard semantics depend on downstream Perfetto behavior rather than this UI layer.
