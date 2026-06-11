# Research: sources/mold/third-party/tbb/include/oneapi/tbb/profiling.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/profiling.h`
Declares instrumentation-facing enums/types and thin wrappers around runtime ITT hooks. Important symbols: `string_resource_index`, `itt_relation`, `notify_type`, `itt_domain_enum`, exported `r1::*` ITT functions, inline wrappers like `create_itt_sync`, `call_itt_notify`, and optional `profiling::event`. Depends on `_config.h`, `_string_resource.h`, platform wchar conversion, and runtime exports. Integration role: gives the rest of oneTBB a uniform profiling API that compiles away when profiling is disabled. Risks/study notes: Windows paths allocate temporary wide strings; behavior varies significantly with `TBB_USE_PROFILING_TOOLS` and level `== 2`.
