# Research: sources/mold/third-party/blake3/c/blake3-config.cmake.in

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/blake3-config.cmake.in`
- Purpose and role: installed package-config template for downstream CMake consumers of the C library.
- Important symbols and dependencies: records `BLAKE3_USE_TBB`, conditionally runs `find_dependency(TBB @TBB_VERSION@)`, then includes generated `blake3-targets.cmake` and calls `check_required_components(blake3)`.
- Risks and study notes: downstream link success depends on this file staying consistent with how the library was built, especially around optional TBB; it is small but ABI-relevant because it controls exported dependency discovery.
