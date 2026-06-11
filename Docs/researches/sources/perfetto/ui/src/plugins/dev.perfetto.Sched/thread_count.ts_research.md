# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_count.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_count.ts`
Purpose: summary counter tracks for runnable-thread count and uninterruptible-sleep-thread count. Important symbols: `threadLevelParallelismInit()`, `RunnableThreadCountTrack`, and `UninterruptibleSleepThreadCountTrack`. Dependencies/integration: both extend `CounterTrack` and rely on the `sched.thread_level_parallelism` Perfetto module. Risks/study notes: these tracks are thin wrappers; most behavior is inherited from `CounterTrack` and the SQL module outputs.
