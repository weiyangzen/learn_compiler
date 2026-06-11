# Research: sources/perfetto/src/trace_processor/importers/etm/storage_handle.cc

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/storage_handle.cc`
Purpose: storage-side helper for ETM opaque payload vectors. It stores/retrieves `Configuration` objects and `TraceBlobView` chunks with row-index consistency checks against generated table IDs.
Integration: bridges generated ETM tables and parallel in-memory payload arrays kept in `TraceStorage`. Study note: ID-to-vector-position equality is an invariant enforced by `PERFETTO_CHECK`.
