# Research: sources/mold/third-party/tbb/include/oneapi/tbb.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb.h`
- Purpose: umbrella header that bulk-includes almost all public oneTBB functionality except allocator libraries and some third-party-dependent headers.
- Important symbols/configuration: guarded by `__TBB_tbb_H`; conditional include of `tbb/concurrent_lru_cache.h` under `TBB_PREVIEW_CONCURRENT_LRU_CACHE`.
- Dependencies: pulls in ranges, allocators, concurrent containers, flow graph, tasking, parallel algorithms, mutexes, schedulers, timing, and version headers.
- Integration role: convenience include for consumers who want a single public entry point instead of fine-grained headers.
- Risks: compile-time cost and macro-surface expansion are much larger than targeted includes; preview features depend on build macros.
- Study notes: file is purely aggregation; no ABI logic beyond what the included headers expose.
