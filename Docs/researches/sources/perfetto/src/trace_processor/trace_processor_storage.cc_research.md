# Research: sources/perfetto/src/trace_processor/trace_processor_storage.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_storage.cc`
- Purpose: thin public wrapper for storage-only trace parsing API.
- Important symbols: `TraceProcessorStorage::CreateInstance`, destructor, and `Parse(std::unique_ptr<uint8_t[]>, size_t)` convenience overload.
- Dependencies: `TraceProcessorStorageImpl`, `TraceBlob`, `TraceBlobView`.
- Integration role: exposes a smaller API than full `TraceProcessorImpl`; converts raw owned buffers into `TraceBlobView` before delegating.
- Risks/study notes: intentionally minimal; the real behavior lives in `TraceProcessorStorageImpl`.
