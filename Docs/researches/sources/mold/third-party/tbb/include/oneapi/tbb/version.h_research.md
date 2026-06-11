# Research: sources/mold/third-party/tbb/include/oneapi/tbb/version.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/version.h`
Declares compile-time version macros and runtime version-query functions. Important symbols/configuration are `TBB_VERSION_MAJOR/MINOR/PATCH`, `TBB_INTERFACE_VERSION`, `__TBB_BINARY_VERSION`, string-building macros, and exported `TBB_runtime_version()`/`TBB_runtime_interface_version()`. Integration role: ABI/version reporting for consumers, build scripts, and diagnostics. Risks/study notes: compile-time and runtime versions can differ; macro output also reflects debug/assert build flags.
