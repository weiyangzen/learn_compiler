# Research: sources/mold/third-party/zlib/CMakeFiles/zlib.dir/build.make

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/CMakeFiles/zlib.dir/build.make`
- Generated Unix Makefiles fragment for the shared `zlib` target. It wires per-source compile rules for the core zlib C files, includes generated dependency/flag/progress fragments, and links `third-party/zlib/libz.so.1.3.1` plus symlinks `libz.so.1` and `libz.so`.
- Important symbols/config: `CMAKE_SOURCE_DIR=/mold`, `CMAKE_BINARY_DIR=/mold`, `zlib_OBJECTS` lists 15 object files, and link execution is delegated through `CMakeFiles/zlib.dir/link.txt`. `.i` and `.s` helper targets expose preprocessing/assembly inspection paths.
- Dependencies/integration: depends on `flags.make`, `compiler_depend.make`, `depend.make`, and the vendored zlib sources; this is build-system glue only, consumed by `make` after CMake generation.
- Risks/study notes: generated file, not authoritative for intent; useful for confirming the exact object set and soname/symlink behavior actually emitted by CMake on this build.
