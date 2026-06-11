# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_data_source.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_data_source.cc`
Implements the per-session live ftrace data source. `descriptor` registers `linux.ftrace` and, on Android, `FillFtraceDataSourceDescriptor(...)` shells out to `atrace --list_categories` to populate descriptor metadata. Runtime methods connect to `FtraceController`: `Initialize(...)` stores the assigned config/parsing view, `Start()` activates tracing and snapshots initial stats, `Flush()` delegates global draining, `OnFtraceFlushComplete()` writes before/after stats plus parse errors and flushes the writer, and the destructor unregisters from the controller if still attached. Dependencies include controller, `CpuReader`, subprocess/string utilities, descriptor/stats protobufs, and trace writing. Risks: descriptor generation depends on an external subprocess with a long timeout, flush completion is broadcast-based so it must tolerate spurious callbacks, and stats emission happens on flush rather than only at stop.
