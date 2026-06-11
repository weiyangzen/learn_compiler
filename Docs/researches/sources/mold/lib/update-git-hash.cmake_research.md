# Research: sources/mold/lib/update-git-hash.cmake

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/update-git-hash.cmake`
- Purpose: CMake script to generate `mold-git-hash.h` without invoking `git`.
- Important symbols/config: reads `.git/HEAD`, resolves loose refs or `packed-refs`, writes `#define MOLD_GIT_HASH "..."` or empty contents.
- Dependencies/integration: invoked by custom target `git_hash` in top-level `CMakeLists.txt`.
- Risks/study notes: assumes standard `.git` layout and simple packed-refs matching; intentionally updates the output file only when contents change to avoid needless rebuilds.
