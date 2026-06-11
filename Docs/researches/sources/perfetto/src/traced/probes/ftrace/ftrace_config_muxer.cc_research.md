# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_config_muxer.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_config_muxer.cc`
This is the core config-union engine for shared kernel ftrace state. It expands requested event specs (`group/*`, bare names, atrace-derived extras, syscall backing events, funcgraph builtins, throttled RSS synthetic replacement), validates and installs kprobes, manages exclusive single-tenant features (`tids_to_trace`, `tracefs_options`, `tracing_cpumask`), merges syscall filters, configures clocks/buffer sizes, drives atrace userspace control, and creates per-data-source `FtraceDataSourceConfig` snapshots. Dependencies are heavy: `Tracefs`, `ProtoTranslationTable`, `AtraceWrapper`, syscall tables, compact sched config, print filtering, stats types, generated ftrace config/protos. Integration-wise, `FtraceController` delegates nearly all persistent kernel-state mutation to this class. Risks are correspondingly high: concurrent-session behavior is intentionally “best effort,” many operations modify global tracefs state, cleanup is split across `RemoveConfig()` and controller-level `ResetCurrentTracer()`, and several unions/intersections prioritize not losing events over strict per-session isolation.
