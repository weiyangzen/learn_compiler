# Research: sources/mold/third-party/tbb/src/tbbmalloc/backref.cpp

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/backref.cpp`
- Purpose: implements the global backreference table used to validate and locate slab blocks and large-object headers from pointers.
- Important symbols: `BackRefBlock`, `BackRefMain`, `initBackRefMain`, `destroyBackRefMain`, `getBackRef`, `setBackRef`, `BackRefIdx::newBackRef`, `removeBackRef`.
- Structure: `BackRefMain` owns a main array of leaf pointers plus initial embedded leaves; each `BackRefBlock` stores many pointer slots, a bump allocator, free list, allocation count, and linkage for reuse and raw-memory cleanup.
- Dependencies: uses `Backend::getBackRefSpace/putBackRefSpace` for storage, `MallocMutex` plus atomics for synchronization, and types from `tbbmalloc_internal.h` such as `BackRefIdx`, `BlockI`, `FreeObject`, `slabSize`.
- Integration role: `frontend.cpp` stores slab block backrefs and large-object header backrefs; pointer recognition (`isLargeObject`, `isSmallObject`) depends on these mappings. Cleanup code also removes backrefs before returning memory.
- Risks: correctness depends on publication ordering around `lastUsed` and `backRefBl[]`; `getBackRef` performs minimal validation before direct pointer arithmetic into leaf blocks. Free-slot recycling stores next pointers inside the entry storage itself, so corruption here can misclassify arbitrary pointers as allocator-owned.
- Study notes: distinguish two levels of allocation pressure: leaf-slot allocation within a `BackRefBlock` and leaf-block growth via `requestNewSpace()`. The “active block + reusable list” policy is optimized for frequent small metadata allocations.
