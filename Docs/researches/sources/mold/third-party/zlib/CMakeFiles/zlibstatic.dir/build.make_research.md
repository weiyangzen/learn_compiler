# Research: sources/mold/third-party/zlib/CMakeFiles/zlibstatic.dir/build.make

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/CMakeFiles/zlibstatic.dir/build.make`
- Generated make fragment for the static `zlibstatic` target. It mirrors the shared target’s per-file compilation, but links `third-party/zlib/libz.a` instead of a shared object.
- Important symbols/config: `zlibstatic_OBJECTS` matches the shared library object list; final archive creation runs via `CMakeFiles/zlibstatic.dir/link.txt` after `cmake_clean_target.cmake`.
- Dependencies/integration: same source and generated dependency inputs as the shared build, but no symlink/version handling because the output is a plain archive.
- Risks/study notes: useful for validating that the static and shared builds compile the same translation units; target-specific compile flags live in the included `flags.make`, not here.
