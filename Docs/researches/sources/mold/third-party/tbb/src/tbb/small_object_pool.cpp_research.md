# Research: sources/mold/third-party/tbb/src/tbb/small_object_pool.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/small_object_pool.cpp`
- Purpose: fast per-thread small-object allocator with private/public freelists for task/runtime objects.
- Important symbols/config: exported `allocate/deallocate` overloads choose pool from `execution_data_ext` or `governor::get_thread_data`; `small_object_pool_impl::allocate_impl`, `deallocate_impl`, `destroy`, `cleanup_list`; `dead_public_list` sentinel marks teardown.
- Dependencies/integration/risk: depends on cache-aligned allocation, `thread_data`, `task_dispatcher`, and governor TLS. Integration role is allocator backend for small runtime objects such as proxies/reference vertices. Risks: cross-thread frees go through `m_public_list`; pool destruction uses counters plus sentinel state, so lifetime bugs would be severe. Study note: small allocations are returned as raw uninitialized memory after explicitly destroying the placeholder `small_object`.
