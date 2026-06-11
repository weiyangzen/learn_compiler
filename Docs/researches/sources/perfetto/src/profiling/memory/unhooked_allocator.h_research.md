# Research: sources/perfetto/src/profiling/memory/unhooked_allocator.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/unhooked_allocator.h`
- Purpose: provides a standard-conforming allocator that routes allocation through explicitly supplied unhooked `malloc/free` function pointers.
- Important symbols/config: template `UnhookedAllocator<T>`, `allocate`, `deallocate`, allocator equality operators.
- Dependencies/integration: intended for code running inside a malloc-hooked process so internal bookkeeping containers do not recurse into profiled allocators.
- Risks/study notes: OOM and size overflow call `std::terminate()` rather than propagating; allocator identity is pointer-based, which matches its intended low-level use.
