# Research: sources/mold/third-party/tbb/CMakeLists.txt

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/CMakeLists.txt`
Primary build orchestrator for oneTBB: sets policies, extracts version/interface/binary numbers from `include/oneapi/tbb/version.h`, defines most build options, chooses output directory naming, finds `Threads`, loads every `cmake/*.cmake`, includes compiler-specific settings, and adds subdirectories for `src`, `test`, `examples`, `benchmark`, Android helpers, Python bindings, and install packaging. Important knobs include `TBB_TEST`, `TBB_BUILD`, `TBBMALLOC_BUILD`, `TBB_ENABLE_IPO`, `TBB_CONTROL_FLOW_GUARD`, `TBB_FILE_TRIM`, `BUILD_SHARED_LIBS`, and `TBB_FIND_PACKAGE`. Risks are high complexity, lots of global state, `file(GLOB)`-based inclusion, and explicit warning that static-library mode is unsupported.
