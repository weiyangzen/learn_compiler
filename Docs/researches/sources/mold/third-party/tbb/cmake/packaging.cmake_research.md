# Research: sources/mold/third-party/tbb/cmake/packaging.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/packaging.cmake`
CPack metadata: sets package name/version, derives archive filename from project/system/output/build-type, and selects ZIP generation. It is packaging glue only. Risk is explicitly documented: multi-config generators are not handled well because the logic depends on `CMAKE_BUILD_TYPE`.
