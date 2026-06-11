# Research: sources/perfetto/src/trace_processor/util/trace_blob.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/trace_blob.cc`
Purpose: core storage/ownership implementation for `TraceBlob`, the owned byte-buffer type used by trace processor readers.

Important symbols/configuration: factory methods `Allocate`, `CopyFrom`, `TakeOwnership`, `FromMmap(base::ScopedMmap)`, and platform-gated `FromMmap(void*, size_t)`. Ownership modes are heap buffer vs null/mmapped. Destructor frees heap memory or resets the mmap handle. Move constructor/assignment transfer buffer state and clear the source.

Dependencies/integration: depends on `ScopedMmap`, platform mmap support, and `RefCounted`. This is low-level binary ingestion infrastructure.

Risks/study notes: move assignment manually destroys and placement-news the object, so invariant changes require care. `FromMmap(void*, size_t)` is unsupported off Unix-like platforms and will fatal.
