# Research: sources/perfetto/src/tracing/core/shared_memory_arbiter_impl.h

Source group: `group-007553-b9e40f2a19bd`
Grouped report: `Docs/researches/groups/group-007553-b9e40f2a19bd_research.md`

## `sources/perfetto/src/tracing/core/shared_memory_arbiter_impl.h`
Purpose: declaration of the concrete `SharedMemoryArbiter` implementation plus the public testing hook `ForEachScrapableChunk()`. The header documents the bound/unbound startup-tracing state machine in detail.

Important symbols/config: `TargetBufferReservation`, `kInvalidBufferId`, `Stats`, `default_page_layout`, lock-protected state like `commit_data_req_`, `pending_writers_`, reservation maps, and direct-patching flags. Dependencies include tracing core ABI/types, `WeakPtr`, `MaybeRtMutex`, `IdAllocator`, and `TraceWriterImpl` friendship.

Integration/risk notes: the header makes the concurrency contract explicit: most mutable state is lock-protected, but producer-endpoint interaction must happen on the bound `TaskRunner`. The `ForEachScrapableChunk()` template is important for SMB scraping semantics: incomplete chunks are only readable when packet count proves at least one full packet exists.
