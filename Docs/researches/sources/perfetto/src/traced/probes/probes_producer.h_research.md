# Research: sources/perfetto/src/traced/probes/probes_producer.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/probes_producer.h`
Declares `ProbesProducer` as both tracing `Producer` and `FtraceController::Observer`. Important structure: lifecycle methods (`OnConnect`, `SetupDataSource`, `StartDataSource`, `StopDataSource`, `Flush`, `ClearIncrementalState`), templated `CreateDSInstance`, trigger activation, watchdog crash flush, and internal maps for owned data sources, per-session descriptor grouping, pending flushes, watchdog timers, inode cache, and reconnection watch. Integration role is the top-level runtime coordinator for all probe data sources; study note: session grouping by `Descriptor*` is what enables post-ftrace fanout into process/inode probes.
