# Research: sources/perfetto/include/perfetto/ext/tracing/core/trace_writer.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/trace_writer.h`
Abstract extension-layer trace writer inheriting from `TraceWriterBase`. It exposes the generated `pbzero::TracePacket` handle type and requires implementations to provide a `writer_id()`. Integration role is the public writer handle returned by shmem arbiters/endpoints; behavior lives in lower layers.
