# Research: sources/mold/third-party/tbb/src/tbbmalloc/tbbmalloc_internal_api.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/tbbmalloc_internal_api.h`
Purpose: tiny C ABI shared between allocator internals and loader/proxy code. Important symbols: `AllocationModeInternalParam::TBBMALLOC_INTERNAL_SOURCE_INCLUDED`, `MallocInitializeITT`, `__TBB_mallocProcessShutdownNotification`, and Windows-only `__TBB_mallocThreadShutdownNotification`. Dependencies: none beyond C/C++ linkage guards. Integration role: keeps shutdown and instrumentation hooks callable across library boundaries without exposing C++ internals. Risks/study notes: ABI surface is intentionally narrow; any signature change is cross-library breaking.
