# Research: sources/perfetto/protos/perfetto/common/data_source_descriptor.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/data_source_descriptor.proto`
- Purpose: producer-advertised capability/metadata schema for trace data sources.
- Important symbols: `DataSourceDescriptor` fields for name/id, start/stop acks, incremental-state clear handling, `no_flush`, `protovm_program`, and lazy descriptors for GPU/track-event/ftrace capabilities.
- Dependencies: imports `ftrace_descriptor.proto`, `gpu_counter_descriptor.proto`, `track_event_descriptor.proto`, `vm_program.proto`.
- Integration role: registration-time contract between producers and tracing service, and source of queryable capability metadata.
- Risks: many fields are version-gated in comments; `protovm_program` implies service-side packet patch processing and version hashing.
- Study notes: `id` is producer-local, not global.
