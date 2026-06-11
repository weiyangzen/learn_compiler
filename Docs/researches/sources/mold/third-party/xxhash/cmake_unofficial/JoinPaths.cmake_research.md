# Research: sources/mold/third-party/xxhash/cmake_unofficial/JoinPaths.cmake

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/cmake_unofficial/JoinPaths.cmake`
Purpose: tiny CMake helper implementing path joining similar to Python `os.path.join`. Important symbols: `join_paths(joined_path first_path_segment ...)` resets on absolute segments and skips empty components. Dependencies/integration: used by the main unofficial CMake file to construct install paths for pkg-config variables. Risks/study notes: explicitly “Windows not supported”, so semantics assume POSIX-style separators.
