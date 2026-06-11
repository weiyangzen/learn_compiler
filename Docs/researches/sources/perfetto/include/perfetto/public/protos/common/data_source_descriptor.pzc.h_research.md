# Research: sources/perfetto/include/perfetto/public/protos/common/data_source_descriptor.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/common/data_source_descriptor.pzc.h`
- Purpose: generated message definition for `DataSourceDescriptor`.
- Key symbols: message `perfetto_protos_DataSourceDescriptor`; fields for `name`, `id`, notify flags, `handles_incremental_state_clear`, `no_flush`, `protovm_program`, and optional descriptor submessages.
- Dependencies/integration: used directly by `PerfettoDsRegister` to describe a data source to the producer/service.
- Risks/study notes: `protovm_program` is declared as `MSG perfetto_protos_VmProgram` but `PerfettoDsRegister` appends raw bytes to that field number; this is compatible only if the payload is already the serialized submessage.
