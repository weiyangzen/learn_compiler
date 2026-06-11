# Research: sources/mold/third-party/tbb/include/oneapi/tbb/scalable_allocator.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/scalable_allocator.h`
Declares C ABI allocation entry points (`scalable_malloc`, `scalable_free`, aligned/posix/command APIs), memory-pool APIs in `rml`, and C++ wrapper allocator `scalable_allocator<T>`. Also optionally exposes a PMR resource via `scalable_memory_resource()`. Depends on `_config.h`, `_utils.h`, export macros, and `<memory_resource>` when available. Integration role: public allocator surface for tbbmalloc, with both C and C++ entry points. Risks/study notes: allocator behavior is runtime-linked, not visible here; exception throwing is compiled out when exceptions are disabled; pool API versioning is explicit in `MemPoolPolicy`.
