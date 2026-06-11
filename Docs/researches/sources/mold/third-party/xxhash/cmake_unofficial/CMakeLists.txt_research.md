# Research: sources/mold/third-party/xxhash/cmake_unofficial/CMakeLists.txt

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/cmake_unofficial/CMakeLists.txt`
Purpose: unofficial CMake build/install script for library and optional `xxhsum` executable. Important configuration: extracts version macros from `xxhash.h`; options `BUILD_SHARED_LIBS`, `XXHASH_BUILD_XXHSUM`, `XXHASH_BUNDLED_MODE`; optional x86 dispatch via `DISPATCH`; installs CMake package files and pkg-config metadata when not bundled. Dependencies: `xxhash.c`, optional `xxh_x86dispatch.c`, CLI sources under `cli/`, helper modules `CMakeDependentOption`, `JoinPaths.cmake`, `CMakePackageConfigHelpers`. Integration role: lets embedders consume xxHash as a CMake subproject or standalone installable package. Risks/study notes: dispatch enablement is gated by host platform string, not target triple; shared-library export is just `XXH_EXPORT`; bundled mode forces static library behavior and suppresses installs.
