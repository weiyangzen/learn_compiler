# Research: sources/perfetto/src/trace_processor/util/bump_allocator.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/bump_allocator.cc`
- Purpose: implementation of a chunked bump allocator with explicit free accounting and ASAN poisoning/unpoisoning.
- Important symbols: local `Allocate`, `Alloc`, `Free`, `GetPointer`, `EraseFrontFreeChunks`, `PastTheEndId`, `TryAllocInLastChunk`.
- Dependencies/integration: uses `base::AlignedAlloc`, `AlignedUniquePtr`, `CircularQueue`, ASAN macros, and runtime checks; useful where stable compact allocation IDs are preferable to raw pointers.
- Risks/study notes: destructor `CHECK`s on leaks; allocation size must be 8-byte aligned and within one chunk; freeing only decrements counters, so reclamation requires `EraseFrontFreeChunks()`.
