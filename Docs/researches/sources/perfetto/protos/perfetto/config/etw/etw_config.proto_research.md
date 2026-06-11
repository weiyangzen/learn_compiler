# Research: sources/perfetto/protos/perfetto/config/etw/etw_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/etw/etw_config.proto`
Defines `EtwConfig` for `windows.etw`, modeled after Windows `EVENT_TRACE_PROPERTIES`. Key symbols are `KernelFlag` and repeated provider-event string lists for scheduler, memory, file, stack sampling, and disk. Integration role is mapping Perfetto tracing requests onto ETW kernel/provider selections. Risks include provider-string correctness and Windows-specific semantic coupling not validated by the schema itself.
