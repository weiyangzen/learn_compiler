# Research: sources/mold/third-party/mimalloc/contrib/vcpkg/vcpkg-cmake-wrapper.cmake

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/contrib/vcpkg/vcpkg-cmake-wrapper.cmake`
Wrapper around `_find_package(${ARGS})` that rewrites discovered include/library dirs for vcpkg layout and aliases `mimalloc` to `mimalloc-static` when only the static target exists. Integration role is smoothing downstream `find_package(mimalloc)` behavior under vcpkg’s packaging conventions. Risk is that it relies on internal path variables like `MIMALLOC_CMAKE_DIR`/`MIMALLOC_VERSION_DIR` being set as expected by the installed config.
