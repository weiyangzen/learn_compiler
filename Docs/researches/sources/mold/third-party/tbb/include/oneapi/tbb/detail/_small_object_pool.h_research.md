# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_small_object_pool.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_small_object_pool.h`
- Purpose: front-end allocator wrapper for runtime small-object pools.
- Important symbols: marker base `small_object_pool`, runtime API `r1::allocate/deallocate`, and `small_object_allocator`.
- Dependencies/integration: used by task-related types and likely other scheduler internals that want pool-backed placement `new` plus ITT notifications.
- Implementation notes: `small_object_allocator::new_object` forwards constructor args after runtime allocation; `delete_object` copies the allocator first so destroying an object that embeds the allocator does not invalidate the deallocation path.
- Risks/study notes: pool ownership/lifetime lives outside this header. `m_pool` starts null and is lazily filled by runtime allocation calls, so deallocation assumes the object came from the same allocator instance lineage.
