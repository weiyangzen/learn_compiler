# Research: sources/mold/third-party/blake3/c/dependencies/CMakeLists.txt

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/dependencies/CMakeLists.txt`
- Purpose: optional dependency hook for TBB.
- Important configuration: `add_subdirectory(tbb)` only when `BLAKE3_USE_TBB` is true.
- Dependencies: local `dependencies/tbb` CMake subtree.
- Integration role: centralizes optional dependency inclusion.
- Risks: no fallback behavior here beyond skipping the subtree.
- Study notes: the actual acquisition logic is in the nested TBB CMake file.
