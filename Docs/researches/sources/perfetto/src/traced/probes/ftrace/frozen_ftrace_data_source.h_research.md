# Research: sources/perfetto/src/traced/probes/ftrace/frozen_ftrace_data_source.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/frozen_ftrace_data_source.h`
Declares `FrozenFtraceDataSource`, a `ProbesDataSource` subclass specialized for post-mortem/per-boot tracefs consumption. Important members are the parsed `FrozenFtraceConfig`, `Tracefs`, `ProtoTranslationTable`, `FtraceDataSourceConfig`, `CpuReader::ParsingBuffers`, per-CPU page quotas, `FtraceMetadata`, parse-error set, and `WeakPtrFactory`. The private constant `kFrozenFtraceMaxReadPages` bounds per-task work to avoid blocking the task runner. Integration role: structurally mirrors live ftrace reading, but without config muxing or live activation. Study note: unlike `FtraceDataSource`, it owns its own translation/parsing state directly because it reads a frozen buffer in one self-contained session.
