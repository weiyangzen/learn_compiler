# Research: sources/perfetto/include/perfetto/trace_processor/trace_blob.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/trace_blob.h`
Move-only owned trace-byte container that can wrap heap buffers or mmapped memory and later participate in intrusive refcounting via `TraceBlobView`. Important symbols are static constructors (`Allocate`, `CopyFrom`, `TakeOwnership`, `FromMmap`), move-only semantics, and ownership state (`kNullOrMmapped`, `kHeapBuf`) plus optional `ScopedMmap`. Dependencies are `base/export.h`, `ref_counted.h`, and forward declaration of `base::ScopedMmap`; integration role is the ingest/storage unit for trace parsing. Risks are platform-specific mmap behavior and the transition model: the object starts single-owner and becomes shared only when wrapped.
