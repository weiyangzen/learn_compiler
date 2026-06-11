# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/active_cpu_count.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/active_cpu_count.ts`
Purpose: counter track showing active CPU count overall or by cluster type. Important symbols: `CPUType`, `ActiveCPUCountTrack`, `sourceTable`, and the module includes in `onInit`. Dependencies/integration: extends `CounterTrack`, queries derived Perfetto module tables/functions, and is registered by the Sched plugin as a summary track. Risks/study notes: correctness depends on `sched.thread_level_parallelism` and `android.cpu.cluster_type` modules being available in the trace processor.
