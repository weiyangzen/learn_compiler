# Research: sources/mold/third-party/tbb/src/tbbmalloc/MapMemory.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/MapMemory.h`
OS-specific virtual-memory allocation helpers for `tbbmalloc`.

- Important symbols/configuration: `MapMemory` and `UnmapMemory` are the public helpers here; Unix-like builds use `mmap`, Windows uses `VirtualAlloc/VirtualFree`, fallback platforms use `malloc/free`; huge-page handling distinguishes `REGULAR`, `PREALLOCATED_HUGE_PAGE`, and `TRANSPARENT_HUGE_PAGE`; `MEMORY_MAPPING_USES_MALLOC` records whether recursion hazards exist.
- Dependencies: platform VM APIs plus allocator utilities like `isAligned`, `HUGE_PAGE_SIZE`, `PageType`, and `MALLOC_ASSERT`.
- Integration role: abstracts raw region acquisition/release for backend allocators, including transparent-huge-page alignment logic in `mmapTHP`.
- Risks: `mmapTHP` assumes address growth/downward-hint behavior and manually trims oversized mappings; failure paths try to preserve `errno`, which is easy to regress; fallback-to-`malloc` builds cannot support recursion protection.
- Study notes: study `mmapTHP` carefully; it is the most allocator-specific, nontrivial path in the file.
