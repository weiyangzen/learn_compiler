# Research: sources/perfetto/src/tracing/core/id_allocator.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/id_allocator.h`
- Purpose: typed wrapper over the generic allocator.
- Important symbols: template `IdAllocator<T>`; `Allocate`, `AllocateMultiple`, `Free`; compile-time constraints require unsigned integral `T` no larger than `uint32_t`.
- Dependencies: STL type traits/vector, `IdAllocatorGeneric`.
- Integration role: gives call sites narrower ID types without templating the heavy generic implementation.
- Risks: `AllocateMultiple` partially allocates then rolls back on exhaustion, so callers should expect all-or-nothing behavior only.
