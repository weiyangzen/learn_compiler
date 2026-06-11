# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_data_source.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_data_source.h`
Declares the session-scoped `FtraceDataSource` object used by `ProbesProducer` and orchestrated by `FtraceController`. Important state includes immutable user `FtraceConfig`, session metadata, start-of-trace stats snapshot, accumulated parse errors, pending flush callbacks, per-CPU bundle end timestamps, assigned config ID, trace writer, controller weak pointer, and pointer to muxer-owned `FtraceDataSourceConfig`. Integration role: this is the per-client parse/write context layered atop the shared controller/muxer infrastructure. Study note: lifetime is delicate by design: `Initialize()` must happen before `Start()`, `parsing_config_` is borrowed rather than owned, and the destructor self-removes from the controller to keep shared state balanced.
