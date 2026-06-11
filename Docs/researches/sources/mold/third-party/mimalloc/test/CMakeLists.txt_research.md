# Research: sources/mold/third-party/mimalloc/test/CMakeLists.txt

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/CMakeLists.txt`
Purpose: defines a small CMake test project for installed mimalloc packages, especially override-linking scenarios.

Important symbols/configuration: requires `find_package(mimalloc 2.2 CONFIG REQUIRED)`; builds dynamic and static override executables, including one that links the raw object file `${MIMALLOC_OBJECT_DIR}/mimalloc${CMAKE_C_OUTPUT_EXTENSION}`; default build type is inferred from build directory name.

Dependencies/integration: consumes install-time variables such as `MIMALLOC_LIBRARY_DIR`, `MIMALLOC_VERSION_DIR`, `MIMALLOC_OBJECT_DIR`, and `MIMALLOC_INCLUDE_DIR`; links either `mimalloc` or `mimalloc-static`.

Risks/study notes: comments note that static-library override can fail if link order puts CRT symbols first; this file validates packaging/linking behavior more than allocator internals.
