# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_config_muxer.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_config_muxer.h`
Declares `FtraceDataSourceConfig` and `FtraceConfigMuxer`. `FtraceDataSourceConfig` is the parser-facing distilled config: event/syscall filters, compact-sched options, optional print filter, atrace app/category state, symbolization flag, buffer watermark percent, fd-returning syscall set, kprobe type map, raw ABI debug flag, and generic-event encoding mode. `FtraceConfigMuxer` exposes lifecycle methods `SetupConfig`, `ActivateConfig`, `RemoveConfig`, `ResetCurrentTracer`, buffer-size/clock accessors, and several testing hooks. Integration role: it is the bridge between user `FtraceConfig` requests and the stable per-data-source parse configuration consumed by `CpuReader`/`FtraceDataSource`. Study note: the internal `FtraceState` tracks both kernel state and enough saved original state to restore exclusive features on last-config teardown.
