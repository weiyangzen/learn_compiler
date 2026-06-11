# Research: sources/mold/third-party/tbb/cmake/sanitize.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/sanitize.cmake`
Global sanitizer enablement via cache variable `TBB_SANITIZE`. It validates `-fsanitize=<value>` support, sets TSAN/LSAN suppression env vars, and appends sanitizer flags to C, C++, and executable linker globals. Risk is broad global mutation rather than per-target scoping, which can surprise transitive builds.
