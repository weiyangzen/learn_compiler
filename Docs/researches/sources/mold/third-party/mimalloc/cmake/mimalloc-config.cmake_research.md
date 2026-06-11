# Research: sources/mold/third-party/mimalloc/cmake/mimalloc-config.cmake

Source group: `group-007390-aac3d3d42d65`
Grouped report: `Docs/researches/groups/group-007390-aac3d3d42d65_research.md`

## `sources/mold/third-party/mimalloc/cmake/mimalloc-config.cmake`
Installed package config loader that includes exported targets and derives `MIMALLOC_*_DIR` variables from the install layout. Important symbols are `MIMALLOC_CMAKE_DIR`, `MIMALLOC_VERSION_DIR`, `MIMALLOC_LIBRARY_DIR`, `MIMALLOC_INCLUDE_DIR`, `MIMALLOC_OBJECT_DIR`, and legacy `MIMALLOC_TARGET_DIR`. Integration role is making CMake consumers work for both top-level and versioned installs. Risk is string-replacement path derivation, which assumes the install tree shape established by `CMakeLists.txt`.
