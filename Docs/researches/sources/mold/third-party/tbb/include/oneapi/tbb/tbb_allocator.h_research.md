# Research: sources/mold/third-party/tbb/include/oneapi/tbb/tbb_allocator.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/tbb_allocator.h`
Provides `tbb_allocator<T>`, a thin allocator wrapper over runtime functions `allocate_memory`/`deallocate_memory`, plus `allocator_type()` reporting whether scalable allocation is active. Depends on `_utils.h`, export/runtime hooks, and optional allocator-traits compatibility shims. Integration role: legacy/general allocator façade that can route through TBB malloc integration or standard allocation depending on runtime state. Risks/study notes: `allocator_type()` naming is counterintuitive because it returns `standard` when `is_tbbmalloc_used()` is true.
