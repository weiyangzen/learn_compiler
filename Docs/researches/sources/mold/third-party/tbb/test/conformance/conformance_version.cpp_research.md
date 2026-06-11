# Research: sources/mold/third-party/tbb/test/conformance/conformance_version.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_version.cpp`
Purpose: validates compile-time and runtime version consistency through `ONETBB_SPEC_VERSION`, `TBB_INTERFACE_VERSION`, `TBB_runtime_interface_version()`, and `TBB_runtime_version()`. It also checks major/minor macro decomposition.
Dependencies/integration: only `common/test.h`, `oneapi/tbb/version.h`, and `cstring`; this is a runtime/ABI sanity test. Risks/study notes: the expected spec version is hardcoded to `104`, so the file must change whenever spec version advances; two test cases share the same name `"Test interface version"`, which can blur failure diagnostics.
