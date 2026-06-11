# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_controller.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_controller.cc`
Owns the live ftrace control loop. It creates the primary `Tracefs`/`ProtoTranslationTable`/`FtraceConfigMuxer`, manages primary and secondary instances, starts/stops data sources, posts periodic `ReadTick` tasks, optionally uses per-CPU buffer-watermark polling, snapshots non-boot clocks, flushes data, dumps stats, performs final cleanup/symbolizer retention logic, parses Android vendor/GKI specifics, and exposes `HardResetFtraceState()` plus helpers like `AbsolutePathForInstance()` and `PollSupportedOnKernelVersion()`. Dependencies include `CpuReader`, `LazyKernelSymbolizer`, `Tracefs`, `FtraceDataSource`, muxer/config utilities, stats parsing, Android atrace/vendor helpers, and generated protos. Integration role: this is the orchestrator that turns kernel ring buffers into Perfetto packets across concurrent sessions and instances. Risks are high and explicit: shared global kernel state, asynchronous task scheduling with generation-based invalidation, kernel-version-dependent polling support, separate teardown paths for muxer vs reader resources, and destructive hard reset behavior.
