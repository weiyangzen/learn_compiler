# Research: sources/mold/third-party/tbb/src/tbbmalloc/tbbmalloc.cpp

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/tbbmalloc.cpp`
Purpose: allocator-library initialization and shutdown registration for shared-library builds. Important symbols: `MALLOCLIB_NAME`, `init_tbbmalloc()`, Windows `DllMain`, and POSIX `RegisterProcessShutdownNotification`. Dependencies: `scalable_malloc`, ITT init hook `MallocInitializeITT`, shutdown callbacks from `tbbmalloc_internal_api.h`, and `dlopen`/Windows loader APIs. Integration role: pins the allocator library to avoid unload-time leaks and routes thread/process detach events to allocator cleanup. Risks/study notes: self-pinning is platform-specific and partly best-effort on POSIX; shutdown behavior depends on loader/destructor order; `MALLOCLIB_NAME` is ABI-sensitive.
