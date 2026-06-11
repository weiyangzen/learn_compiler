# Research: sources/mold/third-party/tbb/examples/common/cmake/modules/FindTBB.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/cmake/modules/FindTBB.cmake`
Fallback `FindTBB` for examples when exported config packages are unavailable. It first tries config mode, then searches environment-derived include/lib paths and constructs imported `TBB::` shared targets for release/debug builds. Risks are no explicit version handling, environment sensitivity, and a minor typo in cleanup (`_TBB_BUILD_MODESS`).
