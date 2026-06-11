# Research: sources/perfetto/src/profiling/memory/wrap_allocators.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/wrap_allocators.h`
- Purpose: declares the allocator wrapper entry points shared by interceptor implementations.
- Important symbols/config: prototypes for wrapped alloc/free/realloc variants including size-aware free and `reallocarray`.
- Dependencies/integration: C-style function-pointer interface makes this easy to bind to platform allocator ABIs.
- Risks/study notes: header carries the abstraction boundary; policy details like report ordering live in the `.cc`.
