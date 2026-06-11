# Research: sources/mold/third-party/tbb/cmake/templates/TBBConfig.cmake.in

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/templates/TBBConfig.cmake.in`
Main `find_package(TBB CONFIG)` template. It defaults requested components, resolves the install root, discovers release/debug libraries in platform-specific directories, creates imported `TBB::` targets, and encodes `tbbmalloc_proxy -> tbbmalloc` as an interface dependency. Risk is rigid filesystem-layout assumptions and template-time branching rather than runtime probing.
