# Research: sources/mold/third-party/tbb/src/tbb/profiling.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/profiling.cpp`
- Purpose: oneTBB runtime bridge to Intel ITT instrumentation. Under `__TBB_USE_ITT_NOTIFY`, it lazily loads the ITT library, creates domains/string handles, and exposes wrappers for sync/task/region/metadata/relation events; otherwise all APIs compile to no-ops.
- Important symbols/config: `ITT_Present`, `ITT_InitializationDone`, `tbb_domains`, `strings_for_itt`, `ITT_DoUnsafeOneTimeInitialization`, `ITT_DoOneTimeInitialization`, `get_itt_domain`, exported wrappers like `itt_task_begin/end`, `itt_region_begin/end`, `itt_metadata_*`, `itt_relation_add`. Domain set is `MAIN/FLOW/ALGO`; resource strings come from `_string_resource.h`.
- Dependencies/integration/risk: depends on `itt_notify.h`, `main.h`, `__TBB_load_ittnotify`, `__TBB_InitOnce`, and TBB config headers. This is central plumbing for scheduler/mutex/task profiling across the runtime. Risks are mostly initialization-order and partial-thread-safety concerns: one path is explicitly “thread-unsafe” and relies on the outer lock discipline; `get_itt_domain` may trigger init on first use; null-domain checks make profiling optional rather than required.
