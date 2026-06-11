# Research: sources/mold/third-party/mimalloc/cmake/mimalloc-config-version.cmake

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/cmake/mimalloc-config-version.cmake`
Version metadata for CMake package consumers, setting `mi_version_major/minor/patch` and standard `PACKAGE_VERSION_*` compatibility flags. Integration role is both internal version source and external `find_package` compatibility logic. Risk is that package compatibility here is minor-version aware and must stay synchronized with the actual release/ABI policy.
