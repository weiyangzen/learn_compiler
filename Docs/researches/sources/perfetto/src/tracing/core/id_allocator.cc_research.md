# Research: sources/perfetto/src/tracing/core/id_allocator.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/id_allocator.cc`
- Purpose: implements a fixed-pool unsigned ID allocator with wraparound search and explicit free.
- Important symbols: `IdAllocatorGeneric::{AllocateGeneric,FreeGeneric,IsEmpty}`; members `max_id_`, `last_id_`, `ids_`.
- Dependencies: only basic STL and Perfetto logging checks.
- Integration role: reusable low-level allocator for writer/chunk/session-like numeric IDs.
- Risks: uses `std::vector<bool>` bitset specialization; `FreeGeneric` logs fatal on invalid frees but returns, so behavior depends on build/assert mode; allocation is O(max_id) worst case.
