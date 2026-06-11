# Research: sources/perfetto/include/perfetto/trace_processor/trace_processor_storage.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/trace_processor_storage.h`
Smaller abstract interface for trace loading only, split from full SQL-capable `TraceProcessor`. Important APIs are `CreateInstance`, virtual `Parse(TraceBlobView)`, convenience `Parse(unique_ptr<uint8_t[]>, size_t)`, `Flush`, and `NotifyEndOfFile`. Dependencies are `base/export.h`, `base/status.h`, `basic_types.h`, and `trace_blob_view.h`; integration role is for embedders that only need ingestion/storage coordination. Study note: this mirrors the ingestion subset of `TraceProcessor`, preserving a lighter dependency surface.
