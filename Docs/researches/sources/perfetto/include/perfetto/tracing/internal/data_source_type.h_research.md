# Research: sources/perfetto/include/perfetto/tracing/internal/data_source_type.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/data_source_type.h`
- Purpose: non-templated representation of a data source type, used especially by the C shared-library API to register runtime-defined sources.
- Important symbols: `DataSourceType::Register`, `UpdateDescriptor`, `TracePrologue`, `TraceEpilogue`, `InstancesIterator`, `BeginIteration`, `NextIteration`, `GetIncrementalState`, callback typedefs for custom TLS/incremental state creation.
- Dependencies/integration: owns a `DataSourceStaticState`, talks to `TracingMuxer`, populates per-thread `TracingTLS`, and lazily initializes per-instance `TraceWriterBase` state.
- Risks/study notes: `TracePrologue` handles reentrancy suppression and generation-based garbage collection of stopped writers. `FirstActiveInstance` deliberately tolerates races with instance destruction by only trusting static storage plus thread-local writers; comments document a narrow recycled-instance race they accept.
