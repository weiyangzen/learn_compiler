# Research: sources/mold/third-party/tbb/include/oneapi/tbb/tbbmalloc_proxy.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/tbbmalloc_proxy.h`
Build/link integration header for replacing CRT allocation routines with TBB malloc, especially on Windows. Important symbols are MSVC `#pragma comment` link directives, the non-MSVC constructor shim invoking `__TBB_malloc_proxy()`, and `TBB_malloc_replacement_log`. Integration role: opt-in binary-level allocator interposition. Risks/study notes: largely platform/linker-specific; inclusion timing matters because comments state the binary must load during startup.
